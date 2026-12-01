# Chương 4. Kết luận

Chương này tổng kết các kết quả đạt được của đề tài *“Xây dựng nền tảng kết nối tuyển dụng và hỗ trợ tạo CV thông minh tích hợp AI”* (SmartHire) trên các khía cạnh phân tích thiết kế, hiện thực hóa hệ thống và kiểm thử, đồng thời đề xuất những hướng phát triển tiếp theo nhằm hoàn thiện và mở rộng nền tảng.

## 4.1. Kết quả đạt được

Sau quá trình nghiên cứu cơ sở lý thuyết, khảo sát nghiệp vụ, thiết kế kiến trúc và triển khai xây dựng, hệ thống SmartHire đã hoàn thành các mục tiêu trọng tâm đề ra, đạt được những kết quả cụ thể trên các phương diện sau:

### 4.1.1. Về mặt phân tích, thiết kế và tài liệu kỹ thuật

- Hoàn thiện bộ tài liệu kỹ thuật chuẩn hóa xuyên suốt vòng đời phát triển phần mềm, bao gồm: Đặc tả yêu cầu phần mềm, mô hình hóa các ca sử dụng, thiết kế kiến trúc hệ thống, thiết kế cơ sở dữ liệu và bộ kịch bản kiểm thử chi tiết.
- Thiết kế thành công mô hình dữ liệu lai trên nền tảng PostgreSQL 16 kết hợp `pgvector`: giữ vững tính toàn vẹn quan hệ (3NF) cho các thực thể nghiệp vụ cốt lõi (tài khoản, doanh nghiệp, tin tuyển dụng, hồ sơ ứng tuyển), đồng thời tận dụng kiểu `JSONB` để lưu trữ linh hoạt cấu trúc CV động và kiểu `Vector(768)` phục vụ tìm kiếm, đối sánh ngữ nghĩa.

### 4.1.2. Về mặt xây dựng sản phẩm phần mềm

Hệ thống SmartHire đã được hiện thực hóa đồng bộ trên cả Backend (ASP.NET Core 10 Web API theo Clean Architecture và CQRS) và Frontend (React 19, TypeScript, Vite, TailwindCSS, TanStack Query, Zustand), đáp ứng đầy đủ 6 phân hệ chức năng cho 3 nhóm tác nhân (**Ứng viên**, **Nhà tuyển dụng**, **Quản trị viên**):

- **Quản lý Tài khoản, Doanh nghiệp và Phân quyền:** Triển khai xác thực an toàn bằng JWT (Access Token và Refresh Token), hỗ trợ đăng nhập Google thông qua Firebase Authentication và phân quyền chặt chẽ theo vai trò. Xây dựng hoàn chỉnh mô hình doanh nghiệp đa thành viên (kiểm soát mã số thuế, mời thành viên, xét duyệt yêu cầu gia nhập, chuyển quyền sở hữu và theo dõi doanh nghiệp).
- **Quản lý Tệp tin và Đa phương tiện:** Tích hợp dịch vụ lưu trữ đám mây Cloudinary để quản lý tập trung ảnh đại diện, logo doanh nghiệp, ảnh thu nhỏ mẫu CV và tệp CV PDF; kiểm soát định dạng, dung lượng và ràng buộc toàn vẹn tham chiếu khi xóa tệp.
- **Công cụ Biên soạn CV theo Mẫu:** Hiện thực hóa kiến trúc tách biệt **Content – Layout – Presentation**; hỗ trợ trình soạn thảo nội dung phong phú (TipTap), xem trước trực quan theo thời gian thực, quản lý đa phiên bản CV, cấu hình trạng thái công khai/riêng tư và kết xuất tệp PDF chuẩn in ấn A4.
- **Tuyển dụng và Quản lý Ứng tuyển:** Hỗ trợ tìm kiếm và lọc tin tuyển dụng đa tiêu chí (ngành nghề, kỹ năng, địa giới hành chính 2 cấp Tỉnh/Thành phố – Phường/Xã, mức lương, hình thức làm việc). Cho phép ứng viên nộp hồ sơ bằng CV trực tuyến hoặc PDF đính kèm, ngăn chặn nộp trùng lặp và theo dõi vòng đời xét duyệt hồ sơ qua nhiều trạng thái, đi kèm trang tổng quan riêng cho Ứng viên và Nhà tuyển dụng.
- **Trợ lý AI và Đề xuất Thông minh:** Tích hợp Google Gemini API kết hợp tìm kiếm ngữ nghĩa trên `pgvector` để cung cấp các tính năng: gợi ý tối ưu câu chữ CV theo chuẩn Google XYZ (hỗ trợ truyền tải phản hồi thời gian thực qua SSE và xử lý hàng loạt), trò chuyện tư vấn cùng Trợ lý AI, phân tích và chấm điểm độ tương thích CV–JD kèm chỉ ra khoảng trống kỹ năng, và xếp hạng/đề xuất việc làm phù hợp.
- **Quản trị Hệ thống và Vận hành thời gian thực:** Xây dựng đầy đủ công cụ kiểm duyệt doanh nghiệp, duyệt tin tuyển dụng, khóa/khôi phục tài khoản, quản lý danh mục dùng chung và thống kê vận hành. Hệ thống tích hợp thông báo thời gian thực qua **SignalR**, bộ nhớ đệm phân tán **Redis** và xử lý tác vụ nền tự động qua **Hangfire** (tự động đóng/hết hạn tin tuyển dụng, dọn dẹp hội thoại AI hết hạn).

### 4.1.3. Về mặt kiểm thử và đóng gói triển khai

- Đóng gói hoàn chỉnh toàn bộ hệ thống (PostgreSQL/pgvector, Redis, Backend API, Frontend Nginx) bằng **Docker Compose**, giúp quá trình cài đặt và vận hành nhất quán giữa các môi trường.
- Thực hiện kiểm thử hệ thống qua **25 kịch bản** với tổng cộng **119 ca kiểm thử** kết hợp trên giao diện người dùng và API. Kết quả ghi nhận **119/119 ca đạt** (tỷ lệ 100%), xác minh tính đúng đắn của các luồng nghiệp vụ, phân quyền và xử lý ngoại lệ.
- Quá trình kiểm thử cũng giúp ghi nhận một số điểm cần tiếp tục đồng bộ chi tiết hơn trong các phiên bản sau, như: sự chênh lệch giới hạn dung lượng tệp PDF giữa bước tải tệp (10 MiB) và bước nộp hồ sơ (5 MiB), cùng việc một số biểu đồ xu hướng trên trang tổng quan vẫn sử dụng giá trị ước lượng hoặc chuỗi mẫu khi thiếu dữ liệu lịch sử theo tháng.

## 4.2. Hướng phát triển

Dựa trên những kết quả đã đạt được và các điểm có thể tối ưu thêm được nhận diện trong quá trình phát triển và kiểm thử, hệ thống SmartHire có thể tiếp tục được hoàn thiện và mở rộng theo các hướng sau:

### 4.2.1. Đồng bộ chi tiết kỹ thuật sau kiểm thử

- Thống nhất quy tắc giới hạn dung lượng tệp PDF (5 MiB hoặc 10 MiB) xuyên suốt từ giao diện người dùng đến các API tải tệp và nộp hồ sơ.
- Thay thế dữ liệu ước lượng/mẫu trên biểu đồ xu hướng của trang tổng quan Quản trị viên và Nhà tuyển dụng bằng truy vấn tổng hợp chuỗi thời gian thực tế từ cơ sở dữ liệu.

### 4.2.2. Nâng cao năng lực Trợ lý AI và xử lý hồ sơ

- **Trích xuất thông tin từ CV PDF:** Bổ sung tính năng cho phép AI tự động bóc tách dữ liệu từ tệp CV PDF tải lên sang cấu trúc JSONB của hệ thống, giúp ứng viên chuyển đổi nhanh hồ sơ có sẵn sang trình biên soạn trực quan và hỗ trợ nhà tuyển dụng chấm điểm đồng nhất cả hồ sơ PDF lẫn CV trực tuyến.
- **Phỏng vấn thử cùng AI:** Phát triển mô-đun mô phỏng phỏng vấn dựa trên ngữ cảnh cụ thể của từng tin tuyển dụng và hồ sơ ứng viên, giúp ứng viên luyện tập và nhận phản hồi trước khi phỏng vấn chính thức.
- **Tối ưu hiệu năng và đánh giá chất lượng AI:** Xây dựng bộ dữ liệu chuẩn để đo lường độ chính xác của thuật toán xếp hạng/chấm điểm tương thích, đồng thời mở rộng cơ chế lưu đệm ngữ nghĩa trên Redis nhằm giảm độ trễ và chi phí gọi API mô hình ngôn ngữ lớn.

### 4.2.3. Mở rộng tính năng tương tác và hệ sinh thái tuyển dụng

- Tích hợp kênh trao đổi trực tuyến và công cụ đặt lịch phỏng vấn đồng bộ giữa Nhà tuyển dụng và Ứng viên ngay trên nền tảng.
- Mở rộng kênh thông báo đa phương tiện qua Email và Web Push Notification song song với thông báo tức thời qua SignalR.
- Hỗ trợ đa ngôn ngữ (Tiếng Việt và Tiếng Anh) cho cả giao diện hệ thống lẫn các mẫu CV nhằm phục vụ nhóm ứng viên và doanh nghiệp hoạt động trong môi trường quốc tế.

### 4.2.4. Hoàn thiện quy trình kiểm thử tự động và vận hành quy mô lớn

- Bổ sung bộ kiểm thử tự động toàn diện (Unit Test, Integration Test cho tầng Application, API và End-to-End Test với Playwright/Cypress) cùng kiểm thử hiệu năng chịu tải vào quy trình CI/CD.
- Triển khai hệ thống giám sát tập trung (ghi log có cấu trúc với `X-Correlation-ID`, Metrics và Tracing) để chủ động theo dõi sức khỏe hệ thống và tối ưu khả năng mở rộng ngang khi triển khai thực tế trên môi trường đám mây.
