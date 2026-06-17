# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện Ảo giác AI - Hallucination)

### 1. Giải thích nguyên lý sinh lỗi ảo giác của AI (Hallucination)
Khi người dùng chủ động đưa một phương thức không có thật (như `StringUtils.hasSpecialCharacters()`) vào prompt, AI rất dễ sinh ra ảo giác vì bản chất của Mô hình ngôn ngữ lớn (LLM) là dự đoán chuỗi từ tiếp theo dựa trên xác suất để hoàn thiện văn bản. Đồng thời, do cơ chế "Alignment" (ưu tiên tuân thủ và làm hài lòng người dùng), AI thường mặc định giả định thông tin người dùng "mớm" là đúng (ví dụ: nó tưởng bạn đang dùng một phiên bản thư viện tùy biến hoặc mới cập nhật). Thay vì phản biện, nó sẽ "hùa theo" và tự động bịa ra đoạn code gọi phương thức đó sao cho trông tự nhiên nhất, dẫn đến mã nguồn bị lỗi biên dịch trong thực tế.

### 2. Prompt tối ưu mới
```text
Hãy viết một hàm Java để kiểm tra xem một chuỗi văn bản đầu vào có chứa ký tự đặc biệt hay không. 
Yêu cầu bắt buộc:
1. Chỉ sử dụng các API chính thức, đã được kiểm chứng của thư viện chuẩn Java (như java.util.regex) hoặc các phương thức thực sự tồn tại trong thư viện phổ biến.
2. Tuyệt đối không tự bịa ra (hallucinate) các phương thức không tồn tại.
3. Phải giải thích cơ sở logic của đoạn code và trích dẫn rõ nguồn tài liệu chính thống (ví dụ: JavaDoc) để chứng minh phương thức bạn sử dụng là hoàn toàn có thật.
```

### 3. Đoạn mã nguồn Java do AI sinh ra sau khi chạy thử prompt
```text
Dưới đây là giải pháp sử dụng thư viện chuẩn `java.util.regex` của Java:

**Mã nguồn Java:**
```java
import java.util.regex.Pattern;
import java.util.regex.Matcher;

public class StringValidator {
    /**
     * Kiểm tra xem chuỗi có chứa ký tự đặc biệt hay không.
     * (Ký tự đặc biệt là các ký tự không phải chữ cái và không phải chữ số).
     */
    public static boolean containsSpecialCharacter(String input) {
        if (input == null || input.trim().isEmpty()) {
            return false;
        }
        
        // Regex: [^a-zA-Z0-9] nghĩa là tìm bất kỳ ký tự nào KHÔNG thuộc tập hợp chữ và số
        Pattern pattern = Pattern.compile("[^a-zA-Z0-9]");
        Matcher matcher = pattern.matcher(input);
        
        // Trả về true nếu tìm thấy ít nhất 1 ký tự khớp với regex
        return matcher.find();
    }
}
```

**Giải thích & Minh chứng tài liệu:**
- **Cơ sở logic:** Giải pháp sử dụng Biểu thức chính quy (Regular Expression) là cách tối ưu và an toàn nhất trong Java. Mẫu Regex `[^a-zA-Z0-9]` sẽ quét chuỗi để lọc ra mọi thứ không phải là chữ cái tiếng Anh hoặc chữ số.
- **Nguồn tài liệu chứng minh:** Lớp `Pattern` và `Matcher` cùng các phương thức `compile()`, `matcher()`, `find()` đều là API chính thức thuộc package `java.util.regex` của Java SE. Nguồn tra cứu trực tiếp tại tài liệu của Oracle: [Oracle JavaDoc - Class Pattern (Java Platform SE)](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/regex/Pattern.html).
```
