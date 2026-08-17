# Bài 5: Dò lỗi & Đóng gói — Cơ chế tự sửa lỗi (Error Feedback Loop)

## 1. Ý tưởng

Khi LLM trả về JSON hỏng (thiếu ngoặc, sai tên trường, thêm văn bản thừa...), Jackson ném
`JsonProcessingException`. Thay vì để hệ thống crash với HTTP 500, ta **gửi chính thông điệp
lỗi của Jackson quay lại cho LLM** kèm lệnh sửa, rồi gọi lại model — tối đa `maxRetries` lần.
Hết lượt mà vẫn fail thì trả về record mặc định (fallback), không ném lỗi ra ngoài.

## 2. Mã nguồn `SelfHealingExtractionService`

```java
package com.rikkei.hr.etl.service;

import com.rikkei.hr.etl.model.CandidateExtraction;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.converter.BeanOutputConverter;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class SelfHealingExtractionService {

    private static final Logger log = LoggerFactory.getLogger(SelfHealingExtractionService.class);

    private final ChatModel chatModel;

    public SelfHealingExtractionService(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    /**
     * Trích xuất dữ liệu với cơ chế tự sửa lỗi (Error Feedback Loop).
     * Gửi lại lỗi parse của Jackson cho LLM tối đa maxRetries lần;
     * nếu vẫn thất bại, trả về fallback mặc định thay vì ném lỗi.
     */
    public CandidateExtraction extractWithRetry(String rawText, int maxRetries) {
        BeanOutputConverter<CandidateExtraction> converter =
                new BeanOutputConverter<>(CandidateExtraction.class);

        String basePrompt = """
                BẠN LÀ MỘT BỘ PHÂN TÍCH CV TỰ ĐỘNG (RESUME PARSER ENGINE).
                Đầu ra duy nhất là chuỗi JSON thuần túy, bắt đầu bằng { và kết thúc bằng },
                KHÔNG có markdown fence, KHÔNG có lời giải thích hay lời chào.

                ## ĐỊNH DẠNG ĐẦU RA
                %s

                ## CV ỨNG VIÊN
                %s
                """.formatted(converter.getFormatInstructions(), rawText);

        String currentPrompt = basePrompt;

        for (int attempt = 1; attempt <= maxRetries; attempt++) {
            try {
                String rawJson = chatModel.call(new Prompt(currentPrompt))
                        .getResult()
                        .getOutput()
                        .getText();

                return converter.convert(rawJson);   // nếu parse OK -> return ngay

            } catch (Exception e) {
                log.warn("Lần thử {} thất bại: {}", attempt, e.getMessage());

                if (attempt == maxRetries) {
                    break;
                }

                // FEEDBACK LOOP: cộng dồn thông điệp lỗi của Jackson vào prompt
                currentPrompt = basePrompt + """

                        ## PHẢN HỒI LỖI TỪ HỆ THỐNG (BẮT BUỘC SỬA)
                        Kết quả JSON lần trước của bạn bị lỗi giải tuần tự hóa với thông báo sau:
                        %s

                        Hãy kiểm tra lại JSON bạn vừa trả về và sửa cho đúng:
                        - Loại bỏ mọi văn bản thừa, markdown fence, lời chào.
                        - Đảm bảo JSON hợp lệ, đủ ngoặc nhọn, đúng tên trường và kiểu dữ liệu
                          theo JSON Schema ở trên.
                        - CHỈ trả về JSON đã sửa, không giải thích gì thêm.
                        """.formatted(escapeMessage(e.getMessage()));
            }
        }

        // Hết maxRetries vẫn fail -> fallback mặc định, KHÔNG ném lỗi ra ngoài
        log.error("Không thể trích xuất sau {} lần thử, trả về fallback", maxRetries);
        return fallback();
    }

    /**
     * Làm sạch chuỗi lỗi trước khi nhúng vào prompt để tránh vỡ text block.
     */
    private String escapeMessage(String message) {
        if (message == null) {
            return "unknown parse error";
        }
        return message
                .replace("\\", "\\\\")
                .replace("\"", "\\\"")
                .replace("\n", " ")
                .replace("\r", " ");
    }

    private CandidateExtraction fallback() {
        return new CandidateExtraction(
                "UNKNOWN",
                null,
                null,
                List.of(),
                null
        );
    }
}
```

### Ví dụ sử dụng

```java
CandidateExtraction result = service.extractWithRetry(resumeText, 3);
if ("UNKNOWN".equals(result.fullName())) {
    // đánh dấu hồ sơ cần xử lý thủ công (manual review queue)
}
```

## 3. Phân tích trade-off của cơ chế Self-Healing

| Tiêu chí | Ưu điểm | Nhược điểm |
|---|---|---|
| **Độ tin cậy (Reliability)** | Biến lỗi 500 chết cứng thành kết quả sửa được — tỷ lệ parse thành công tăng đáng kể (thường 95% → 99%+ với 2–3 lần thử) | Nếu model bị hallucination lặp lại cùng kiểu lỗi, retry không giúp gì — vẫn fallback |
| **Chi phí token (Cost)** | Chỉ tốn thêm token khi có lỗi (exception path), không tốn ở path thành công | Mỗi lần retry tốn **toàn bộ prompt gốc + lỗi feedback** (input tăng), trung bình +30–50% token cho những trường hợp lỗi; mô hình trả càng dài thì càng đắt |
| **Latency (Độ trễ)** | Không ảnh hưởng tới request thành công (vẫn 15–20s như thường) | Request lỗi bị kéo dài: 1 lần retry = gấp đôi thời gian, 2 lần = gấp 3... → tệ nhất 60s+ cho maxRetries=3, dễ chạm timeout của client/proxy |
| **Độ phức tạp code** | Logic đơn giản (1 vòng lặp + catch) | Cần escape message lỗi, cần fallback hợp lý, cần log để debug |

### Khuyến nghị khi áp dụng thực tế

1. **maxRetries nên = 2** — cân bằng giữa tỷ lệ thành công (đa số lỗi sửa được ở lượt 1) và
   latency/chi phí (tệ nhất 3 lần gọi = 45–60s, vượt timeout mặc định của nhiều client).
2. **Chỉ feedback `exception.getMessage()`** — thông điệp của Jackson (`Unrecognized field ...`,
   `Unexpected end-of-input ...`) rất cụ thể, LLM hiểu ngay nên sửa gì. Không cần gửi stacktrace.
3. **Không bao giờ ném lỗi sau khi đã dùng hết lượt** — trả fallback + đánh dấu hồ sơ đưa vào
   hàng đợi xử lý thủ công, đúng tinh thần "không crash hệ thống ETL".
4. **Timeout từng call** — đặt timeout cho mỗi `chatModel.call()` để tổng thời gian retry có
   chặn trên, tránh treo thread khi API LLM chậm bất thường.
5. Kết hợp với **Bài 1**: prompt nâng cao (rõ ràng, cấm fence, cấm lời thừa) giảm tần suất lỗi
   ban đầu → giảm cả chi phí token lẫn latency của vòng retry.