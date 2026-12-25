# Hướng dẫn bật Đồng bộ đa thiết bị (Miễn phí & Riêng tư)

Ứng dụng **Kinh Dịch Carl Jung** hỗ trợ đồng bộ **tự động** giữa máy tính, điện thoại và máy tính bảng bằng một **kho GitHub riêng tư (Private Repository)** — hoàn toàn miễn phí, không cần máy chủ trung gian và dữ liệu thuộc toàn quyền sở hữu của bạn.

* **Được đồng bộ:** Toàn bộ Nhật ký Đồng bộ tính (các lần gieo quẻ, câu hỏi, tâm trạng, giấc mơ, ghi chú tự chiêm nghiệm, bài phân tích AI đã lưu, thẻ tag, ghi chú cập nhật theo thời gian) và cài đặt giao diện/phương pháp mặc định.
* **KHÔNG đồng bộ (chỉ lưu cục bộ từng máy):** `Gemini / OpenAI API key`, `GitHub Token`, và `Mật khẩu mã hóa AES-GCM`.
* **Gộp thông minh (Smart Merge):** Nếu bạn gieo quẻ offline trên 2 máy khác nhau rồi mới kết nối mạng, ứng dụng tự động gộp cả 2 quẻ mà không bao giờ ghi đè làm mất dữ liệu. Nếu cùng 1 quẻ bị sửa ghi chú ở 2 máy offline, bản mới hơn được giữ và bản còn lại được lưu dự phòng ngay bên dưới để bạn không mất suy tư nào.

---

## Bước 1: Tạo 1 kho GitHub riêng tư để chứa dữ liệu (30 giây)
1. Đăng nhập GitHub → bấm dấu **+** góc trên bên phải → **New repository**.
2. Điền:
   * **Repository name:** `jung-iching-data`
   * **Visibility:** chọn **Private** (rất quan trọng để nhật ký của bạn luôn riêng tư).
   * Tích chọn **Add a README file** (để kho được khởi tạo sẵn nhánh `main`).
3. Bấm **Create repository**.

---

## Bước 2: Tạo Fine-grained Personal Access Token (30 giây)
1. Mở trang tạo token: https://github.com/settings/personal-access-tokens/new
2. Điền:
   * **Token name:** `Jung I Ching Sync`
   * **Expiration:** chọn thời hạn phù hợp (ví dụ `1 year` hoặc `No expiration`).
   * **Repository access:** chọn **Only select repositories** → chọn đúng kho `jung-iching-data`.
   * Mở mục **Permissions → Repository permissions → Contents** → đổi sang **Read and write**.
3. Kéo xuống dưới cùng bấm **Generate token** → **Copy** đoạn mã `github_pat_…` vừa tạo.

---

## Bước 3: Thiết lập trên máy tính (máy thứ nhất)
1. Mở ứng dụng Kinh Dịch Carl Jung → bấm biểu tượng **⚙ Cài đặt** góc trên bên phải → chọn tab **Đồng bộ đa máy (GitHub)**.
2. Bật **Bật tự động đồng bộ ngầm**.
3. Nhập:
   * **Tên kho riêng tư:** dạng `ten-tai-khoan/jung-iching-data`
   * **GitHub Fine-grained Personal Access Token:** dán mã `github_pat_…`
   * *(Tùy chọn)* Bật **Mã hóa đầu cuối AES-GCM** và nhập một mật khẩu chung nếu muốn mã hóa cả file JSON trên GitHub.
4. Bấm **Kiểm tra kết nối** → thấy báo `Kết nối thành công ... Private (riêng tư ✓)`.
5. Bấm **Đồng bộ ngay** để đẩy dữ liệu hiện tại lên kho riêng tư.

---

## Bước 4: Thiết lập nhanh trên điện thoại / máy thứ hai (10 giây bằng mã QR)
* **Cách nhanh nhất:** Trên máy tính, ở mục **Đồng bộ đa máy (GitHub)** bấm nút **Tạo mã QR sang máy khác**, rồi dùng camera điện thoại quét mã QR (lưu ý mở khi ứng dụng đã được deploy lên GitHub Pages/Vercel hoặc cùng mạng LAN). Cấu hình sẽ tự động điền và đồng bộ ngay!
* **Hoặc nhập thủ công:** Nhập lại Tên kho + Token (và mật khẩu AES-GCM nếu có bật) giống Bước 3 trên thiết bị thứ hai.
