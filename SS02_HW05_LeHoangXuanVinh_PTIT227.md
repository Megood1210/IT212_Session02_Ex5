*Bối cảnh và ý đồ thiết kế quy trình 2 bước
-Trong các hệ thống nghiệp vụ thực tế, việc chỉ yêu cầu AI sinh mã nguồn một lần là chưa đủ vì AI có thể tạo ra các lỗi logic tiềm ẩn dù code vẫn biên dịch và chạy 
được. Vì vậy, quy trình gồm:
+Bước 1 (Code Generation): Yêu cầu AI đóng vai lập trình viên tạo mã nguồn theo đặc tả nghiệp vụ.
+Bước 2 (AI Auditing): Yêu cầu một AI khác (hoặc cùng AI nhưng với vai trò độc lập) đóng vai kiểm toán viên/kỹ sư kiểm thử để phản biện, tìm lỗi và đề xuất cải tiến.
-Cách làm này giúp giảm nguy cơ tin tưởng mù quáng vào kết quả đầu tiên của AI và tăng độ tin cậy của mã nguồn.
*Prompt sinh mã nguồn (Bước 1)
Bạn là một Senior Java Developer.

Hãy xây dựng lớp TicketValidator bằng Java để kiểm tra tính hợp lệ của mã vé xe khách GreenBus.

Quy tắc nghiệp vụ:

1. Mã vé phải có định dạng:

   BUS-XX-YYMMDD

Trong đó:
- BUS là tiền tố cố định.
- XX là mã tỉnh/thành gồm đúng 2 chữ cái in hoa từ A-Z.
- YYMMDD là ngày đi xe.

Ví dụ:
BUS-HN-260615
BUS-SG-260701

2. Các trường hợp không hợp lệ phải trả về false:
- ticketCode == null
- ticketCode rỗng hoặc chỉ chứa khoảng trắng
- sai định dạng
- ngày không tồn tại (ví dụ 321332)
- ngày đi nhỏ hơn ngày hiện tại

3. Ưu tiên sử dụng thư viện java.time của Java.

4. Không được để phát sinh NullPointerException.

5. Viết:
- phương thức validate(String ticketCode)
- hàm main minh họa tối thiểu 5 test case

6. Giải thích ngắn gọn cách hoạt động.
*Prompt kiểm chứng độc lập (Bước 2)
Bạn không còn là lập trình viên tạo code.

Bạn là một Kỹ sư Kiểm thử và Kiểm toán mã nguồn độc lập (Independent Code Auditor).

Nhiệm vụ:

1. Đọc mã nguồn Java được cung cấp bên dưới.
2. Không giả định rằng code đúng.
3. Tìm mọi lỗi logic tiềm ẩn, lỗi bảo mật, lỗi xử lý biên.

Đặc biệt kiểm tra:

- NullPointerException
- Chuỗi rỗng hoặc khoảng trắng
- Regex có đủ chặt chẽ không
- Xử lý ngày tháng không hợp lệ
- Chuyển giao năm mới
- Sai lệch khi dùng LocalDate.now()
- Vé ngày hôm nay có được chấp nhận không
- Lỗi khi parse ngày
- Các trường hợp BUS-HN-991332, BUS-HN-250229,...

Hãy trả lời theo cấu trúc:

1. Các lỗi tìm thấy
2. Mức độ nghiêm trọng
3. Ví dụ tái hiện lỗi
4. Cách sửa đề xuất
5. Mã nguồn đã sửa
*Mã nguồn Java sinh ra lần đầu ở Bước 1
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

public class TicketValidator {

    public static boolean validate(String ticketCode) {

        if (ticketCode == null || ticketCode.trim().isEmpty()) {
            return false;
        }

        if (!ticketCode.matches("BUS-[A-Z]{2}-\\d{6}")) {
            return false;
        }

        String datePart = ticketCode.substring(7);

        DateTimeFormatter formatter =
                DateTimeFormatter.ofPattern("yyMMdd");

        LocalDate tripDate =
                LocalDate.parse(datePart, formatter);

        return !tripDate.isBefore(LocalDate.now());
    }
}
*Phần AI tự kiểm duyệt chỉ ra lỗi ở Bước 2
Các lỗi tìm thấy:

1. Lỗi nghiêm trọng:
   LocalDate.parse() có thể ném DateTimeParseException.

Ví dụ:

BUS-HN-991332

=> Regex hợp lệ
=> Parse thất bại
=> Chương trình crash

2. Lỗi nghiệp vụ:

YYMMDD sử dụng năm 2 chữ số.

Ví dụ:

260615

Java có thể diễn giải thế kỷ không đúng với mong muốn nghiệp vụ.

3. Thiếu xử lý explicit cho ngày không tồn tại:

BUS-HN-250230
BUS-HN-991332

4. Không có try-catch.

5. Hàm validate có thể ném exception thay vì trả false.

Khuyến nghị:

- Bao parse bằng try-catch.
- Sử dụng ResolverStyle.STRICT.
- Kiểm tra ngày hợp lệ trước khi so sánh.
- Dùng java.time.LocalDate toàn bộ.
*Mã nguồn Java tối ưu cuối cùng sau khi đã được sửa đổi theo kết quả kiểm duyệt (sử dụng thư viện java.time.LocalDate hiện đại)
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.time.format.ResolverStyle;

public class TicketValidator {

    private static final DateTimeFormatter FORMATTER =
            DateTimeFormatter.ofPattern("uuMMdd")
                    .withResolverStyle(ResolverStyle.STRICT);

    public static boolean validate(String ticketCode) {

        // Null hoặc rỗng
        if (ticketCode == null || ticketCode.trim().isEmpty()) {
            return false;
        }

        // Kiểm tra định dạng BUS-XX-YYMMDD
        if (!ticketCode.matches("^BUS-[A-Z]{2}-\\d{6}$")) {
            return false;
        }

        try {

            String datePart = ticketCode.substring(7);

            LocalDate tripDate =
                    LocalDate.parse(datePart, FORMATTER);

            LocalDate today = LocalDate.now();

            // Không cho phép ngày quá khứ
            return !tripDate.isBefore(today);

        } catch (DateTimeParseException ex) {

            // Ngày không hợp lệ
            return false;
        }
    }

    public static void main(String[] args) {

        System.out.println(validate(null));

        System.out.println(validate(""));

        System.out.println(validate("BUS-HN-991332"));

        System.out.println(validate("BUS-HN-250230"));

        System.out.println(validate("BUS-HN-260615"));

        System.out.println(validate("BUS-SG-260701"));
    }
}
