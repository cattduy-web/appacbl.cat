# Hướng Dẫn Triển Khai & Cập Nhật (PWA)

Tài liệu này hướng dẫn cách đưa ứng dụng ACB Leasing lên web và quy trình cập nhật an toàn.

## 1. Triển Khai Lên GitHub Pages (Khuyên dùng)
GitHub Pages là nơi lưu trữ miễn phí, an toàn và dễ cập nhật.
1.  **Tạo Repository**: Tạo một repo mới trên GitHub (VD: `acb-leasing-app`).
2.  **Upload Code**: Đẩy toàn bộ source code hiện tại lên repo này.
3.  **Kích hoạt Pages**:
    - Vào **Settings** -> **Pages**.
    - Tại mục **Source**, chọn branch `main` và folder `/ (root)`.
    - Nhấn **Save**.
4.  **Truy cập**: Link ứng dụng sẽ có dạng `https://<username>.github.io/acb-leasing-app`.

## 2. Cài Đặt Ứng Dụng (PWA)
Sau khi truy cập web lần đầu:
- **Trên PC (Chrome/Edge)**: Nhìn lên thanh địa chỉ, bạn sẽ thấy biểu tượng **Install** (Cài đặt). Nhấn vào để cài ứng dụng về máy.
- **Trên Mobile (iOS/Android)**: Nhấn nút **Share** (Chia sẻ) -> chọn **Add to Home Screen** (Thêm vào màn hình chính).

Ứng dụng sau khi cài đặt sẽ hoạt động như một phần mềm độc lập, không cần thanh địa chỉ trình duyệt.

## 3. Quy Trình Cập Nhật Ứng Dụng
Để cập nhật tính năng mới mà không làm mất dữ liệu của người dùng:

### Bước 1: Cập nhật Code
- Thực hiện thay đổi code (sửa lỗi, thêm tính năng) trên máy của bạn.

### Bước 2: Tăng Phiên Bản Cache
- Mở file `sw.js`.
- Tìm dòng đầu tiên: `const CACHE_NAME = 'acb-leasing-v3';`
- Thay đổi số phiên bản lên tiếp theo (VD: `v4`).
  ```javascript
  const CACHE_NAME = 'acb-leasing-v4';
  ```
- Việc này bắt buộc để trình duyệt biết cần tải lại file mới về máy người dùng.

### Bước 3: Deploy (Đưa lên web)
- Upload code mới (đã sửa `sw.js`) lên GitHub.
- GitHub Pages sẽ tự động cập nhật sau vài phút.

### Bước 4: Người dùng nhận cập nhật
- Khi người dùng mở ứng dụng, phiên bản mới sẽ được tải ngầm.
- Lần mở ứng dụng **tiếp theo** (tắt hẳn ứng dụng và mở lại), phiên bản mới sẽ được áp dụng.

## 4. An Toàn Dữ Liệu
> [!IMPORTANT]
> Dữ liệu của ứng dụng được lưu trên trình duyệt của người dùng (Local Storage).
> Khi cập nhật phiên bản web, dữ liệu **KHÔNG** bị mất đi.

Tuy nhiên để an toàn tuyệt đối, người dùng nên:
1.  Vào phần **Cài đặt & Dữ liệu**.
2.  Nhấn **Kết nối File để Tự động lưu** (nếu dùng Chrome/Edge trên PC).
3.  Hoặc nhấn **Tải Bản Sao Lưu** định kỳ.
