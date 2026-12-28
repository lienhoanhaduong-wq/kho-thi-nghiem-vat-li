# Kho Thí Nghiệm Vật Lí Ảo (GitHub + Netlify)

Kho lưu trữ và trình chiếu các phòng thí nghiệm Vật lí tương tác 2.5D chuẩn SGK Vật lí 10–12 (GDPT 2018), tích hợp tính năng **thêm thí nghiệm mới ngay trên web và tự động đồng bộ lên GitHub → Netlify**.

## Thiết lập 1 lần duy nhất (3 phút)

### Bước 1: Tạo kho lưu trữ trên GitHub
1. Đăng nhập [GitHub](https://github.com) → bấm **New repository**.
2. Đặt tên kho (ví dụ: `kho-thi-nghiem-vat-li`), chọn **Public**, bấm **Create repository**.
3. Bấm **uploading an existing file** → kéo thả toàn bộ các tệp và thư mục `labs/` đã giải nén vào → bấm **Commit changes**.

### Bước 2: Kết nối GitHub với Netlify
1. Đăng nhập [Netlify](https://app.netlify.com) → chọn **Add new site → Import an existing project → GitHub**.
2. Chọn kho `kho-thi-nghiem-vat-li`.
3. Kiểm tra **Branch to deploy** là `main`, **Publish directory** là `.` (dấu chấm), để trống **Build command** → bấm **Deploy site**.
4. Vào **Site configuration → Change site name** để đổi đường link đẹp (ví dụ: `vatli-thayhoan.netlify.app`).

### Bước 3: Bật nút "Đăng thẳng lên GitHub" ngay trên trang web (tùy chọn, cực tiện)
1. Vào GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Mục **Repository access**: chọn **Only select repositories** → chọn đúng kho `kho-thi-nghiem-vat-li`.
3. Mục **Permissions → Repository permissions → Contents**: chọn **Read and write** → bấm **Generate token** và sao chép mã token.
4. Mở trang web Netlify của bạn → bấm nút **Cài đặt GitHub** ở góc trên → dán tên tài khoản, tên kho và mã token (chỉ lưu riêng trên trình duyệt máy của bạn, học sinh không bao giờ thấy).
5. Từ nay về sau, mỗi khi làm thêm thí nghiệm `.html` mới, bạn chỉ cần mở web → bấm **+ Thêm thí nghiệm (.html)** → chọn **Lưu vĩnh viễn lên GitHub & Netlify**. Sau ~15 giây học sinh sẽ thấy ngay bài mới trên đúng đường link cũ!
