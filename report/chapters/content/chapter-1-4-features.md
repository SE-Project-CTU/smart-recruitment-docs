# 1.4. Các tính năng của hệ thống

Mục này tổng hợp các tính năng của hệ thống SmartHire thông qua sơ đồ Use Case tổng quát và danh sách chức năng chi tiết được tổ chức theo sáu phân hệ nghiệp vụ cốt lõi, tương ứng với phần thiết kế và cài đặt ở Chương 2.

## 1.4.1. Sơ đồ Use Case tổng quát

Hệ thống SmartHire phục vụ bốn nhóm tác nhân chính: **Khách truy cập**, **Ứng viên**, **Nhà tuyển dụng** và **Quản trị viên**. Trong đó, Khách truy cập có thể xem thông tin công khai và tìm kiếm việc làm/doanh nghiệp trước khi đăng ký tài khoản để trở thành Ứng viên hoặc Nhà tuyển dụng.

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor "Khách truy cập" as Guest
actor "Ứng viên" as Candidate
actor "Nhà tuyển dụng" as Recruiter
actor "Quản trị viên" as Admin

Guest <|-- Candidate
Guest <|-- Recruiter

rectangle "Hệ thống SmartHire" {
  usecase "Tìm kiếm & xem việc làm" as UC_SearchJob
  usecase "Xem & khám phá doanh nghiệp" as UC_ViewCompany
  usecase "Đăng ký / Đăng nhập & quản lý tài khoản" as UC_Auth
  usecase "Tải lên & quản lý tệp đa phương tiện" as UC_Media

  usecase "Duyệt mẫu & biên soạn CV (Live Preview)" as UC_CV
  usecase "Lưu tin & theo dõi doanh nghiệp" as UC_SaveFollow
  usecase "Ứng tuyển & theo dõi hồ sơ" as UC_Apply
  usecase "Phân tích phù hợp CV-JD & gợi ý việc làm AI" as UC_AIMatch
  usecase "Cải thiện nội dung CV & hội thoại Trợ lý AI" as UC_AIChat
  usecase "Xem tổng quan ứng viên" as UC_CandDash

  usecase "Quản lý doanh nghiệp & thành viên" as UC_Company
  usecase "Đăng & quản lý tin tuyển dụng" as UC_JobPost
  usecase "Quản lý ứng viên & cập nhật xét tuyển" as UC_RecApp
  usecase "Xem tổng quan nhà tuyển dụng" as UC_RecDash

  usecase "Xác minh doanh nghiệp & kiểm duyệt tin" as UC_Moderation
  usecase "Quản lý tài khoản người dùng" as UC_AdminUser
  usecase "Quản lý mẫu CV & danh mục dùng chung" as UC_Catalog
  usecase "Xem thống kê tổng quan & phát thông báo" as UC_AdminDash
}

Guest --> UC_SearchJob
Guest --> UC_ViewCompany
Guest --> UC_Auth

Candidate --> UC_Media
Candidate --> UC_CV
Candidate --> UC_SaveFollow
Candidate --> UC_Apply
Candidate --> UC_AIMatch
Candidate --> UC_AIChat
Candidate --> UC_CandDash

Recruiter --> UC_Media
Recruiter --> UC_Company
Recruiter --> UC_JobPost
Recruiter --> UC_RecApp
Recruiter --> UC_RecDash

Admin --> UC_Auth
Admin --> UC_Moderation
Admin --> UC_AdminUser
Admin --> UC_Catalog
Admin --> UC_AdminDash
@enduml
```

**Hình 1.1. Sơ đồ Use Case tổng quát hệ thống SmartHire**

---

## 1.4.2. Các chức năng theo từng phân hệ

### Phân hệ Quản lý Tài khoản, Doanh nghiệp và Phân quyền

- **Đăng ký tài khoản:** Cho phép khách truy cập đăng ký tài khoản với vai trò Ứng viên hoặc Nhà tuyển dụng bằng email/mật khẩu hoặc thông qua Google (Firebase Authentication), kiểm tra trùng lặp email/số điện thoại trước khi tạo tài khoản.
- **Đăng nhập, làm mới phiên và đăng xuất:** Xác thực người dùng bằng mật khẩu hoặc Google, cấp phát Access Token và Refresh Token (lưu trong cookie bảo mật), hỗ trợ tự động làm mới phiên và thu hồi token khi đăng xuất.
- **Quản lý thông tin tài khoản và đổi mật khẩu:** Cho phép người dùng xem và cập nhật họ tên, số điện thoại, ảnh đại diện cá nhân, đồng thời hỗ trợ đổi mật khẩu an toàn với xác thực mật khẩu hiện tại.
- **Quản lý doanh nghiệp và thành viên:** Cho phép nhà tuyển dụng tạo hồ sơ doanh nghiệp gắn với mã số thuế, cập nhật thông tin/logo, gửi lời mời thành viên, xét duyệt yêu cầu gia nhập, chuyển quyền sở hữu và rời doanh nghiệp.
- **Khám phá, theo dõi doanh nghiệp và danh sách tuyển dụng:** Cho phép khách truy cập và ứng viên tìm kiếm, xem hồ sơ doanh nghiệp cùng các tin đang tuyển; ứng viên đã đăng nhập có thể theo dõi hoặc bỏ theo dõi doanh nghiệp.

### Phân hệ Quản lý Tệp tin và Đa phương tiện

- **Tải lên và quản lý tệp đa phương tiện:** Hỗ trợ tải lên hình ảnh (ảnh đại diện, logo doanh nghiệp, ảnh thu nhỏ mẫu CV) và tệp PDF (CV cá nhân), lưu trữ trên dịch vụ đám mây Cloudinary; kiểm soát định dạng, dung lượng, quyền truy cập và từ chối xóa tệp đang được tham chiếu.

### Phân hệ Công cụ Biên soạn CV theo Mẫu

- **Duyệt mẫu CV và tạo CV:** Cho phép ứng viên tìm kiếm, lọc và xem trước các mẫu CV chuẩn hóa (Harvard, Modern Two-Column, Executive, Creative), sau đó khởi tạo bản CV mới sao chép cấu trúc và bố cục mặc định từ mẫu.
- **Biên soạn và quản lý CV:** Hỗ trợ chỉnh sửa nội dung trực quan với trình soạn thảo TipTap, tùy biến bố cục/kiểu dáng theo thời gian thực (Live Preview), lưu các mốc phiên bản CV, bật/tắt trạng thái công khai, xuất tệp PDF chuẩn A4 và xóa mềm CV.
- **Quản lý thư viện mẫu CV (Quản trị viên):** Cho phép quản trị viên cập nhật thông tin, ảnh thu nhỏ và bật/tắt trạng thái hiển thị của các mẫu CV trên hệ thống.

### Phân hệ Tuyển dụng và Quản lý Ứng tuyển

- **Tìm kiếm và xem chi tiết việc làm:** Hỗ trợ tìm kiếm và lọc tin tuyển dụng đa tiêu chí (từ khóa, ngành nghề, kỹ năng, địa điểm, dải lương, hình thức làm việc, cấp bậc) và xem chi tiết mô tả công việc.
- **Lưu và bỏ lưu tin tuyển dụng:** Cho phép ứng viên đánh dấu lưu các tin tuyển dụng đang phát hành để theo dõi lại hoặc bỏ lưu khi không còn nhu cầu.
- **Đăng và quản lý tin tuyển dụng:** Cho phép nhà tuyển dụng thuộc doanh nghiệp đã xác minh tạo, chỉnh sửa, cấu hình trọng số so khớp (tổng 100%) và đóng tin tuyển dụng; hệ thống tự động hết hạn tin quá hạn qua tác vụ nền Hangfire.
- **Ứng tuyển và theo dõi hồ sơ:** Cho phép ứng viên nộp hồ sơ bằng phiên bản CV trực tuyến hoặc tệp PDF đính kèm thư giới thiệu, ngăn chặn nộp trùng, xem lịch sử xét duyệt và rút hồ sơ trước vòng phỏng vấn.
- **Quản lý ứng viên theo tin tuyển dụng:** Cho phép nhà tuyển dụng xem danh sách ứng viên theo từng tin, xem trước CV, tham khảo điểm tương thích AI và cập nhật trạng thái xét tuyển qua các giai đoạn (kèm tự động đóng tin khi đủ chỉ tiêu).
- **Tổng quan ứng viên và Tổng quan nhà tuyển dụng:** Cung cấp màn hình tổng hợp số liệu, biểu đồ xu hướng và các tác vụ truy cập nhanh riêng biệt theo vai trò Ứng viên và Nhà tuyển dụng.

### Phân hệ Trợ lý AI và Đề xuất Thông minh

- **Phân tích mức độ phù hợp giữa CV và tin tuyển dụng:** Sử dụng Google Gemini API kết hợp vector nhúng (`pgvector`) để chấm điểm độ tương thích CV–JD, phân tích điểm mạnh, khoảng trống kỹ năng và lưu kết quả phục vụ cả ứng viên lẫn nhà tuyển dụng.
- **Gợi ý việc làm phù hợp:** Kết hợp tìm kiếm ngữ nghĩa theo vector nhúng và xếp hạng tức thời theo ngữ cảnh hồ sơ để đề xuất danh sách công việc phù hợp cho ứng viên.
- **AI hỗ trợ cải thiện nội dung CV:** Cung cấp gợi ý tối ưu câu chữ theo chuẩn Google XYZ cho từng mục hoặc toàn bộ CV, hỗ trợ truyền tải phản hồi thời gian thực qua SSE mà không tự động ghi đè dữ liệu của người dùng.
- **Quản lý hội thoại AI:** Cho phép ứng viên tạo phiên trò chuyện với Trợ lý AI gắn ngữ cảnh CV, gửi câu hỏi tư vấn, ghim hoặc xóa hội thoại; hệ thống tự động dọn dẹp hội thoại hết hạn qua tác vụ nền.

### Phân hệ Quản trị Hệ thống Vận hành

- **Xác minh doanh nghiệp và kiểm duyệt tin tuyển dụng:** Cho phép quản trị viên thẩm định, phê duyệt hoặc từ chối hồ sơ doanh nghiệp; duyệt phát hành, từ chối hoặc đóng các tin tuyển dụng vi phạm.
- **Quản lý trạng thái tài khoản người dùng:** Cho phép quản trị viên tra cứu danh sách người dùng và thực hiện khóa hoặc khôi phục tài khoản theo quy tắc bảo toàn quyền quản trị.
- **Quản lý danh mục dùng chung:** Quản lý tập trung nhóm ngành nghề, ngành nghề, kỹ năng và địa giới hành chính (Tỉnh/Thành phố, Phường/Xã) theo cơ chế kích hoạt/vô hiệu hóa an toàn.
- **Thống kê tổng quan quản trị:** Cung cấp bảng số liệu tổng hợp, lọc chỉ tiêu phát sinh theo khoảng ngày và biểu đồ phân bố trạng thái doanh nghiệp, tin tuyển dụng và xu hướng ứng tuyển.
- **Thông báo thời gian thực:** Cho phép người dùng xem, đánh dấu đã đọc, xóa thông báo cá nhân và nhận cập nhật tức thời qua SignalR; quản trị viên có thể phát thông báo hệ thống theo vai trò hoặc toàn hệ thống.
- **Cung cấp danh mục công khai:** Cung cấp API và bộ chọn dữ liệu ngành nghề, kỹ năng, địa điểm đang hoạt động cho các biểu mẫu tìm kiếm và đăng tin trên toàn hệ thống.
