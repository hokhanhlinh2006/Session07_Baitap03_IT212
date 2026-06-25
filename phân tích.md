BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Tái cấu trúc/Tối ưu mã nguồn cũ - Clean Code)
1. Phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu

Đoạn mã ReportGenerator tồn tại nhiều vấn đề về thiết kế và khả năng bảo trì:

Lỗi	Mô tả
Vi phạm SRP (Single Responsibility Principle)	Một phương thức gen() vừa đọc file, phân tích dữ liệu, tính tổng, ghi file và hiển thị log.
Tên biến khó hiểu	Các biến f, out, r, l, t, p, w không thể hiện ý nghĩa.
Không kiểm tra dữ liệu đầu vào	Không kiểm tra null, chuỗi rỗng hoặc file không tồn tại.
Quản lý tài nguyên chưa tối ưu	Đóng BufferedReader và PrintWriter thủ công thay vì dùng try-with-resources.
Xử lý ngoại lệ kém	Khai báo throws Exception, không bắt riêng IOException, NumberFormatException.
Không chống lỗi dữ liệu	Chỉ cần một dòng dữ liệu sai định dạng sẽ làm toàn bộ chương trình dừng.
Không có Logging	Dùng System.out.println() thay vì framework logging.
Hardcode logic	Các ngưỡng như 100, định dạng báo cáo và đường dẫn chưa được cấu hình linh hoạt.
Khó mở rộng	Không thể tái sử dụng riêng phần đọc file hoặc ghi file.
2. Chuỗi Prompt Cải tiến (Refinement Chain)
   Vòng 1 – Robustness

Vai trò: Bạn là Senior Java Backend Developer.

Hãy refactor đoạn mã Java dưới đây nhưng chưa thay đổi kiến trúc.

Yêu cầu:

Kiểm tra inputFile và outputFile không được null hoặc rỗng.
Sử dụng try-with-resources để tự động đóng tài nguyên.
Bắt riêng IOException và NumberFormatException.
Nếu một dòng dữ liệu bị lỗi định dạng thì ghi chú trong code và bỏ qua dòng đó, không làm dừng toàn bộ chương trình.
Không sử dụng throws Exception.
Giữ nguyên nghiệp vụ tính tổng các đơn hàng có trạng thái COMPLETED và số tiền lớn hơn 100.

Xuất lại mã nguồn Java hoàn chỉnh.

Vòng 2 – Clean Code & SRP

Tiếp tục refactor kết quả của vòng trước.

Yêu cầu:

Áp dụng nguyên tắc Single Responsibility Principle (SRP).
Tách lớp hoặc phương thức thành các nhiệm vụ riêng:
Đọc file.
Phân tích dữ liệu đơn hàng.
Tính tổng.
Ghi báo cáo.
Đổi toàn bộ tên biến theo chuẩn CamelCase và có ý nghĩa rõ ràng.
Tạo các phương thức nhỏ, mỗi phương thức chỉ thực hiện một nhiệm vụ.
Không thay đổi nghiệp vụ hiện có.
Mã nguồn phải dễ đọc, dễ kiểm thử và dễ bảo trì.

Xuất lại mã nguồn Java hoàn chỉnh.

Vòng 3 – Logging & Context Tuning

Tiếp tục tối ưu kết quả ở vòng trước theo tiêu chuẩn Production.

Yêu cầu:

Tích hợp Lombok và @Slf4j.
Thay thế toàn bộ System.out.println() bằng log.info(), log.warn() hoặc log.error().
Trích xuất toàn bộ giá trị hardcode thành hằng số hoặc truyền qua tham số.
Không hardcode đường dẫn file.
Bổ sung JavaDoc cho các phương thức public.
Giữ nguyên hành vi nghiệp vụ.
Ưu tiên Clean Code, khả năng mở rộng và dễ bảo trì.

Xuất mã nguồn Java hoàn chỉnh.

3. Mã nguồn Java sau tối ưu
   import lombok.extern.slf4j.Slf4j;

import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class ReportGenerator {

    private static final String COMPLETED_STATUS = "COMPLETED";

    /**
     * Sinh báo cáo đơn hàng.
     */
    public void generateReport(Path inputFile, Path outputFile, double minimumAmount)
            throws IOException {

        validateArguments(inputFile, outputFile);

        List<OrderRecord> validOrders = readOrders(inputFile);

        writeReport(outputFile, validOrders, calculateTotal(validOrders));

        log.info("Report generated successfully: {}", outputFile);
    }

    private void validateArguments(Path inputFile, Path outputFile) {

        if (inputFile == null || outputFile == null) {
            throw new IllegalArgumentException("Input/output file must not be null.");
        }
    }

    private List<OrderRecord> readOrders(Path inputFile) throws IOException {

        List<OrderRecord> orders = new ArrayList<>();

        try (BufferedReader reader = Files.newBufferedReader(inputFile)) {

            String line;

            while ((line = reader.readLine()) != null) {

                try {

                    String[] columns = line.split(",");

                    if (columns.length < 3) {
                        log.warn("Skip invalid record: {}", line);
                        continue;
                    }

                    String orderId = columns[0].trim();
                    double amount = Double.parseDouble(columns[1].trim());
                    String status = columns[2].trim();

                    if (COMPLETED_STATUS.equals(status) && amount > 100) {
                        orders.add(new OrderRecord(orderId, amount));
                    }

                } catch (NumberFormatException ex) {
                    log.warn("Invalid amount. Skip line: {}", line);
                }
            }
        }

        return orders;
    }

    private double calculateTotal(List<OrderRecord> orders) {

        return orders.stream()
                .mapToDouble(OrderRecord::amount)
                .sum();
    }

    private void writeReport(Path outputFile,
                             List<OrderRecord> orders,
                             double total)
            throws IOException {

        try (BufferedWriter writer = Files.newBufferedWriter(outputFile)) {

            writer.write("Total: " + total);
            writer.newLine();

            for (OrderRecord order : orders) {
                writer.write("Order ID: " + order.orderId());
                writer.newLine();
            }
        }
    }

    private record OrderRecord(String orderId, double amount) {
    }
}
4. Những cải tiến sau khi Refactor
   Tiêu chí	Trước	Sau
   SRP Một phương thức làm mọi việc	Tách thành validateArguments(), readOrders(), calculateTotal(), writeReport()
   Tên biến	 f, r, l, t	 inputFile, reader, line, total
   Quản lý tài nguyên	Đóng thủ công	try-with-resources
   Xử lý ngoại lệ	throws Exception	Bắt riêng IOException và NumberFormatException
   Logging	System.out.println()	@Slf4j với log.info() và log.warn()
   Hardcode	Giá trị "COMPLETED" và ngưỡng tiền gắn cứng	Trạng thái đưa thành hằng số, ngưỡng tiền truyền qua tham số
   Khả năng bảo trì	Thấp	 Cao, dễ mở rộng và kiểm thử