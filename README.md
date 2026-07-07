# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## 1. Phân tích các trường hợp biên khi import chuỗi JSON từ hệ thống cũ
Hệ thống cũ khi xuất dữ liệu JSON thô có thể sinh ra rất nhiều lỗi dữ liệu do không đồng bộ về mặt kiểm duyệt:
1. **Thiếu trường ID giao dịch hoặc ID trống:** JSON có cấu trúc `"id": ""` hoặc thiếu hoàn toàn thuộc tính `"id"`.
2. **Sai định dạng số tiền (amount):** Trường `"amount"` có thể chứa chuỗi chữ không chuyển đổi được sang số (ví dụ `"abc"`), hoặc có giá trị âm (`-50000`) hay bằng không.
3. **Trạng thái (status) không chuẩn hóa:** Trạng thái có thể chứa các giá trị khác ngoài `"SUCCESS"` và `"FAILED"` (như `"PENDING"`, `"PROCESSING"` hoặc viết thường `"success"`).
4. **Sai định dạng thời gian (transactionDate):** Chuỗi ngày tháng không đúng chuẩn ISO-8601 (ví dụ `"07/07/2026"` thay vì `"2026-07-07T08:55:46"`), khiến parser ngày giờ bị lỗi sập.
5. **Cấu trúc JSON bị hỏng:** Thiếu dấu ngoặc, phẩy,... khiến toàn bộ chuỗi JSON không thể parse được.

---

## 2. Nội dung Prompt tối ưu thiết kế

```text
Hãy đóng vai trò là một Senior Java Developer. Tôi cần bạn viết một class Java có tên là TransactionParser để đọc và chuẩn hóa dữ liệu giao dịch từ hệ thống Core Banking cũ dưới dạng một chuỗi JSON thô (Raw JSON string).

[Cấu phần kỹ thuật & Nghiệp vụ]
1. Đầu vào (Input): Một chuỗi JSON thô đại diện cho danh sách giao dịch. Mỗi đối tượng gồm các thuộc tính: id, amount, status, transactionDate. Trong chuỗi sẽ cài cắm các dữ liệu lỗi biên (như thiếu id, amount là chữ "abc", status không hợp lệ).
2. Đầu ra (Output): Trả về đối tượng List<TransactionDTO>. Với TransactionDTO là một Java 17 record gồm các trường: String id, double amount, String status, LocalDateTime transactionDate.
3. Ràng buộc kỹ thuật:
   - Sử dụng thư viện Jackson ObjectMapper của Spring Boot để parse JSON.
   - Kiểm duyệt dữ liệu biên: số tiền amount phải lớn hơn 0, status chỉ chấp nhận "SUCCESS" hoặc "FAILED" (không phân biệt chữ hoa thường nhưng khi map vào record phải chuẩn hóa thành chữ hoa).
   - Nếu phát hiện dòng giao dịch nào không hợp lệ, hãy bỏ qua dòng đó, ghi log lỗi bằng Slf4j mà không làm sập toàn bộ tiến trình đọc các dòng khác.
4. Dry-run CoT: Hãy trình bày luồng suy luận từng bước (CoT) để phác thảo thuật toán và cấu trúc parse an toàn trước khi viết code Java.
```

---

## 3. Minh chứng chạy thực tế (Phản hồi của AI)

```markdown
### Phản hồi từ AI (Senior Java Developer):

#### 1. Quy trình Dry-run CoT & Phác thảo thuật toán
* **Bước 1:** Sử dụng `ObjectMapper` từ Jackson để đọc chuỗi JSON đầu vào thành một `JsonNode` (dạng cây) hoặc `List<Map>`. Do dữ liệu thô có thể lỗi cấu pháp JSON tổng thể, ta bọc toàn bộ khối đọc ngoài cùng bằng block try-catch.
* **Bước 2:** Duyệt qua từng phần tử trong mảng JSON. 
* **Bước 3:** Ở mỗi phần tử, sử dụng cấu trúc try-catch nội bộ để xử lý riêng biệt. Nếu có lỗi parse ở dòng này, log lỗi và tiếp tục vòng lặp (không ném lỗi ra ngoài làm sập luồng).
* **Bước 4 (Kiểm duyệt dữ liệu):**
  - Đọc `id`: kiểm tra null/rỗng.
  - Đọc `amount`: parse sang double, kiểm tra có $\le 0$ hay không.
  - Đọc `status`: so sánh không phân biệt chữ hoa thường với "SUCCESS" hoặc "FAILED".
  - Đọc `transactionDate`: sử dụng `LocalDateTime.parse` theo chuẩn ISO-8601.
* **Bước 5:** Nếu tất cả hợp lệ, tạo `TransactionDTO` record mới và thêm vào danh sách kết quả.

---

#### 2. Mã nguồn Java hoàn chỉnh do AI sinh ra

```java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.extern.slf4j.Slf4j;

import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class TransactionParser {

    private final ObjectMapper objectMapper = new ObjectMapper();

    public List<TransactionDTO> parseTransactions(String rawJson) {
        List<TransactionDTO> validTransactions = new ArrayList<>();

        if (rawJson == null || rawJson.trim().isEmpty()) {
            log.warn("Dữ liệu JSON đầu vào trống");
            return validTransactions;
        }

        try {
            // Parse chuỗi JSON thành mảng JsonNode
            JsonNode rootNode = objectMapper.readTree(rawJson);
            if (!rootNode.isArray()) {
                log.error("Dữ liệu JSON đầu vào không phải là một mảng");
                return validTransactions;
            }

            for (JsonNode node : rootNode) {
                try {
                    // 1. Kiểm tra và parse ID
                    String id = node.has("id") ? node.get("id").asText() : null;
                    if (id == null || id.trim().isEmpty()) {
                        log.warn("Bỏ qua giao dịch: ID bị null hoặc rỗng");
                        continue;
                    }

                    // 2. Kiểm tra và parse Amount
                    double amount = 0;
                    if (node.has("amount")) {
                        String amountStr = node.get("amount").asText();
                        try {
                            amount = Double.parseDouble(amountStr);
                        } catch (NumberFormatException e) {
                            log.warn("Bỏ qua giao dịch ID {}: Số tiền '{}' không phải là số hợp lệ", id, amountStr);
                            continue;
                        }
                    } else {
                        log.warn("Bỏ qua giao dịch ID {}: Thiếu thuộc tính amount", id);
                        continue;
                    }

                    if (amount <= 0) {
                        log.warn("Bỏ qua giao dịch ID {}: Số tiền phải lớn hơn 0 (Nhận được: {})", id, amount);
                        continue;
                    }

                    // 3. Kiểm tra và parse Status
                    String status = node.has("status") ? node.get("status").asText().toUpperCase() : null;
                    if (!"SUCCESS".equals(status) && !"FAILED".equals(status)) {
                        log.warn("Bỏ qua giao dịch ID {}: Trạng thái '{}' không hợp lệ", id, status);
                        continue;
                    }

                    // 4. Kiểm tra và parse TransactionDate
                    LocalDateTime transactionDate = null;
                    if (node.has("transactionDate")) {
                        String dateStr = node.get("transactionDate").asText();
                        try {
                            transactionDate = LocalDateTime.parse(dateStr); // Mặc định chuẩn ISO-8601
                        } catch (DateTimeParseException e) {
                            log.warn("Bỏ qua giao dịch ID {}: Sai định dạng ngày giờ '{}'", id, dateStr);
                            continue;
                        }
                    } else {
                        log.warn("Bỏ qua giao dịch ID {}: Thiếu trường transactionDate", id);
                        continue;
                    }

                    // Tạo đối tượng TransactionDTO record hợp lệ
                    validTransactions.add(new TransactionDTO(id, amount, status, transactionDate));

                } catch (Exception e) {
                    log.error("Lỗi không xác định khi parse dòng giao dịch cụ thể: {}", e.getMessage());
                }
            }

        } catch (Exception e) {
            log.error("Lỗi cú pháp nghiêm trọng, không thể parse chuỗi JSON: {}", e.getMessage());
        }

        return validTransactions;
    }
}
```

#### Định nghĩa Java Record TransactionDTO:
```java
public record TransactionDTO(
        String id,
        double amount,
        String status,
        LocalDateTime transactionDate
) {}
```
```
