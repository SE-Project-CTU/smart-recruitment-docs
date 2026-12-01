# PHỤ LỤC

Phụ lục này cung cấp hướng dẫn chi tiết về yêu cầu môi trường, quy trình cài đặt, cấu hình và vận hành hệ thống SmartHire, cũng như hướng dẫn sử dụng các chức năng chính theo từng vai trò người dùng.

## 1. Hướng dẫn cài đặt

Hệ thống SmartHire được đóng gói hoàn chỉnh bằng Docker Compose gồm 4 dịch vụ: Cơ sở dữ liệu PostgreSQL 16 tích hợp `pgvector`, bộ nhớ đệm Redis 7, dịch vụ Backend ASP.NET Core 10 Web API và giao diện Frontend React 19 phục vụ qua Nginx.

### 1.1. Yêu cầu môi trường

Để cài đặt và chạy toàn bộ hệ thống theo phương thức khuyến nghị qua container, máy chủ hoặc máy cá nhân cần cài đặt sẵn:
- **Git** (dùng để tải mã nguồn).
- **Docker Desktop** (trên Windows/macOS) hoặc **Docker Engine kèm Docker Compose** (trên Linux).

*(Không bắt buộc cài đặt trực tiếp .NET SDK hay Node.js trên máy host khi triển khai bằng Docker).*

### 1.2. Các bước cài đặt và khởi chạy

**Bước 1: Tải mã nguồn dự án**

```bash
git clone <url-repository>
cd smart-recruitment-app
```

**Bước 2: Cấu hình biến môi trường**

Sao chép tệp mẫu `.env.example` thành tệp cấu hình tại `Backend/.env`:

```bash
# Linux / macOS / Git Bash
cp .env.example Backend/.env

# Windows PowerShell
Copy-Item .env.example Backend/.env
```

Mở tệp `Backend/.env` và cập nhật các thông số cần thiết:
- **Cơ sở dữ liệu PostgreSQL:** `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`.
- **Bảo mật & Phiên đăng nhập:** `Jwt__SigningKey`, `Cors__AllowedOrigins`.
- **Tài khoản Quản trị viên khởi tạo:** `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `ADMIN_FULL_NAME`.
- **Dịch vụ lưu trữ đám mây Cloudinary:** `Cloudinary__CloudName`, `Cloudinary__ApiKey`, `Cloudinary__ApiSecret`.
- **Dịch vụ Trí tuệ nhân tạo Google Gemini:** `Gemini__ApiKey`, `Gemini__Model`, `Gemini__EmbeddingModel`.
- **Bộ nhớ đệm Redis:** `Redis__Enabled`, `Redis__Password`.
- **Xác thực Google (Firebase Authentication):** Các biến `Firebase__*` (cho Backend) và `VITE_FIREBASE_*` (cho Frontend nếu bật đăng nhập Google).

**Bước 3: Khởi động hệ thống bằng Docker Compose**

Tại thư mục gốc dự án (`smart-recruitment-app`), chạy lệnh sau để build và khởi chạy toàn bộ các dịch vụ:

```bash
docker compose --env-file Backend/.env up --build -d
```

**Bước 4: Kiểm tra trạng thái và truy cập**

Kiểm tra các container đang hoạt động bằng lệnh:

```bash
docker compose ps
```

Sau khi các dịch vụ khởi động thành công, có thể truy cập hệ thống qua các địa chỉ mặc định sau:
- **Giao diện người dùng (Frontend):** `http://localhost:5173`
- **Tài liệu và thử nghiệm API (Swagger UI):** `http://localhost:5190/swagger`
- **Bảng theo dõi tác vụ nền (Hangfire Dashboard):** `http://localhost:5190/hangfire`

### 1.3. Một số lệnh vận hành thường dùng

- Xem nhật ký hoạt động của Backend API: `docker compose logs api --tail=50`
- Xem nhật ký hoạt động của Frontend: `docker compose logs frontend --tail=30`
- Dừng hệ thống nhưng giữ lại dữ liệu: `docker compose down`
- Dừng hệ thống và xóa toàn bộ dữ liệu volume để khởi tạo lại từ đầu: `docker compose down -v`

---

## 2. Hướng dẫn sử dụng chương trình

### 2.1. Đăng ký, đăng nhập và quản lý tài khoản

1. **Đăng ký tài khoản:** Truy cập `http://localhost:5173`, chọn **Đăng ký**, lựa chọn vai trò **Ứng viên** hoặc **Nhà tuyển dụng**, nhập họ tên, email, mật khẩu, đồng ý điều khoản và xác nhận. Ngoài ra, người dùng có thể chọn đăng ký/đăng nhập nhanh bằng tài khoản Google.
2. **Đăng nhập và bảo mật phiên:** Nhập email và mật khẩu tại trang **Đăng nhập**. Hệ thống tự động cấp phát và làm mới phiên làm việc an toàn.
3. **Quản lý hồ sơ cá nhân:** Tại mục **Hồ sơ cá nhân / Cài đặt tài khoản**, người dùng có thể cập nhật thông tin liên hệ, tải lên và cắt ảnh đại diện, hoặc đổi mật khẩu.

### 2.2. Hướng dẫn dành cho Ứng viên

1. **Biên soạn và quản lý CV theo mẫu:**
   - Truy cập mục **Mẫu CV** để duyệt danh sách mẫu CV (Harvard, Modern Two-Column, Executive, Creative) và xem trước bố cục.
   - Chọn **Sử dụng mẫu** để mở trình biên soạn trực quan: chỉnh sửa nội dung từng mục, kéo thả thay đổi vị trí khối, tùy chỉnh màu sắc/phông chữ và quan sát kết quả tức thời trên khung xem trước thời gian thực.
   - Lưu các mốc phiên bản CV, bật/tắt trạng thái công khai và nhấn **Xuất PDF** để tải về bản in chuẩn khổ A4.
2. **Sử dụng Trợ lý AI:**
   - Ngay trong trình biên soạn CV, chọn tính năng **Cải thiện bằng AI** trên từng mục hoặc toàn bộ CV để nhận gợi ý viết lại câu chữ chuyên nghiệp theo ngữ cảnh công việc.
   - Sử dụng **Phân tích độ phù hợp CV–JD** khi xem một tin tuyển dụng cụ thể để xem điểm tương thích (%) và danh sách kỹ năng còn thiếu cần bổ sung.
   - Trò chuyện trực tiếp với Trợ lý AI để được tư vấn chỉnh sửa hồ sơ và định hướng nghề nghiệp.
3. **Tìm kiếm việc làm và ứng tuyển:**
   - Truy cập trang **Tìm việc làm**, lọc tin theo từ khóa, ngành nghề, kỹ năng, địa điểm (Tỉnh/Thành phố, Phường/Xã), mức lương và hình thức làm việc.
   - Lưu các tin quan tâm vào danh sách **Việc làm đã lưu** hoặc theo dõi trang doanh nghiệp để nhận cập nhật tin mới.
   - Nhấn **Ứng tuyển**, chọn một bản CV trực tuyến có sẵn trên SmartHire hoặc tải lên tệp PDF cá nhân kèm thư giới thiệu, sau đó theo dõi tiến trình xét duyệt (Đã nộp, Đã tiếp nhận, Mời phỏng vấn, Trúng tuyển, Từ chối) tại trang **Tổng quan ứng viên** và **Hồ sơ đã nộp**.

### 2.3. Hướng dẫn dành cho Nhà tuyển dụng

1. **Thiết lập và quản lý doanh nghiệp:**
   - Sau khi đăng nhập với vai trò Nhà tuyển dụng, truy cập mục **Quản lý doanh nghiệp** để tạo hồ sơ công ty mới (nhập tên, mã số thuế, thông tin liên hệ, logo và giấy phép kinh doanh) hoặc gửi yêu cầu gia nhập doanh nghiệp đã tồn tại.
   - Chủ sở hữu doanh nghiệp có thể mời thêm thành viên tuyển dụng qua email, duyệt yêu cầu gia nhập, phân quyền quản trị nội bộ hoặc chuyển quyền sở hữu.
2. **Đăng và quản lý tin tuyển dụng:**
   - Khi doanh nghiệp đã được Quản trị viên xác minh, chọn **Đăng tin tuyển dụng**, điền đầy đủ tiêu đề, mô tả, yêu cầu, địa điểm, dải lương, kỹ năng bắt buộc và cấu hình bộ trọng số so khớp (tổng bằng 100%).
   - Tin sau khi gửi sẽ chuyển sang trạng thái chờ duyệt; sau khi được phê duyệt, tin sẽ hiển thị công khai và nhà tuyển dụng có thể chỉnh sửa hoặc chủ động đóng tin khi đã đủ chỉ tiêu.
3. **Sàng lọc hồ sơ và theo dõi tổng quan:**
   - Mở chi tiết tin tuyển dụng hoặc mục **Quản lý ứng viên** để xem danh sách hồ sơ đã nộp, xem trực tiếp CV trực tuyến/PDF và tham khảo điểm tương thích do AI phân tích.
   - Cập nhật trạng thái xử lý hồ sơ theo từng giai đoạn kèm ghi chú phản hồi cho ứng viên; theo dõi các chỉ số tuyển dụng tại trang **Tổng quan nhà tuyển dụng**.

### 2.4. Hướng dẫn dành cho Quản trị viên

1. **Kiểm duyệt doanh nghiệp và tin tuyển dụng:**
   - Truy cập cổng quản trị tại mục **Kiểm duyệt doanh nghiệp** để đối chiếu thông tin pháp lý, xác minh hoặc từ chối hồ sơ doanh nghiệp kèm lý do.
   - Truy cập **Kiểm duyệt tin tuyển dụng** để phê duyệt tin hợp lệ, từ chối tin vi phạm hoặc đóng các tin đang phát hành khi cần thiết.
2. **Quản lý người dùng, mẫu CV và danh mục dùng chung:**
   - Tại mục **Quản lý người dùng**, tra cứu tài khoản theo vai trò/trạng thái và thực hiện khóa hoặc khôi phục tài khoản vi phạm.
   - Tại mục **Quản lý mẫu CV** và **Quản lý danh mục**, thêm mới, chỉnh sửa hoặc bật/tắt các mẫu CV, nhóm ngành, ngành nghề, kỹ năng và địa giới hành chính.
3. **Thống kê vận hành và phát thông báo:**
   - Theo dõi số liệu tổng quan, biểu đồ phân bố trạng thái doanh nghiệp/tin đăng và biến động theo khoảng ngày tại **Tổng quan quản trị**.
   - Sử dụng chức năng **Phát thông báo** để gửi cảnh báo thời gian thực tới từng nhóm vai trò cụ thể hoặc toàn bộ người dùng trên hệ thống.
