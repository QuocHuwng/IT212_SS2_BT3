BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện Ảo giác AI - Hallucination)
1. Giải thích nguyên lý sinh lỗi ảo giác (Hallucination)

AI tạo mã nguồn dựa trên xác suất và các mẫu dữ liệu đã học thay vì thực sự kiểm tra thư viện đang tồn tại.
Khi người dùng đưa vào prompt một phương thức có vẻ hợp lý như StringUtils.hasSpecialCharacters(),
AI có thể giả định rằng phương thức này tồn tại và sinh ra mã nguồn sử dụng nó mà không xác minh.

Nguyên nhân:
- AI bị ảnh hưởng bởi thông tin dẫn dắt trong prompt.
- Tên phương thức nghe hợp lý và phù hợp với chức năng của lớp StringUtils.
- AI không tự động biên dịch hoặc kiểm tra thư viện thực tế.
- Nếu prompt không yêu cầu kiểm chứng tài liệu chính thức, AI dễ bịa ra API không tồn tại.

Hậu quả:
- Mã nguồn không biên dịch được.
- Gây lỗi khi phát triển phần mềm.
- Làm giảm độ tin cậy của kết quả sinh bởi AI.

2. Prompt tối ưu mới

Hãy viết một hàm Java kiểm tra xem một chuỗi có chứa ký tự đặc biệt hay không.

Yêu cầu:
- Chỉ sử dụng các API chính thức của Java Standard Library hoặc thư viện phổ biến có tài liệu chính thức.
- Không được tự tạo hoặc giả định sự tồn tại của bất kỳ phương thức nào.
- Trước khi viết mã, hãy giải thích phương thức hoặc lớp sẽ sử dụng và nêu rõ lý do lựa chọn.
- Dẫn chiếu tài liệu chính thức hoặc tên lớp/phương thức trong JDK để chứng minh API đó tồn tại.
- Nếu không tìm thấy API phù hợp, hãy sử dụng Regular Expression (Regex) của Java.
- Cung cấp ví dụ kiểm thử và giải thích kết quả.

3. Mã nguồn Java sinh ra từ Prompt mới

import java.util.regex.Pattern;

public class SpecialCharacterChecker {

    private static final Pattern SPECIAL_CHARACTER_PATTERN =
            Pattern.compile("[^a-zA-Z0-9 ]");

    public static boolean hasSpecialCharacter(String input) {

        if (input == null || input.isEmpty()) {
            return false;
        }

        return SPECIAL_CHARACTER_PATTERN.matcher(input).find();
    }

    public static void main(String[] args) {

        System.out.println(hasSpecialCharacter("HelloWorld"));
        System.out.println(hasSpecialCharacter("Hello@World"));
        System.out.println(hasSpecialCharacter("Java 17"));
        System.out.println(hasSpecialCharacter("#SpringBoot"));
    }
}

4. Giải thích API được sử dụng

Đoạn mã sử dụng:
- java.util.regex.Pattern
- Pattern.compile()
- Matcher.find()

Đây đều là các API chính thức của Java Standard Library (JDK).

Regex [^a-zA-Z0-9 ] có nghĩa:
- ^ bên trong [] dùng để phủ định.
- a-zA-Z0-9 là các ký tự chữ và số hợp lệ.
- Dấu cách được cho phép.
- Nếu xuất hiện ký tự khác, hàm trả về true.
