# PROMPT
Bạn là một kỹ sư phần mềm cấp cao và kiến trúc sư hệ thống chuyên phát triển ứng dụng Android.

Nhiệm vụ: Viết hướng dẫn chi tiết từng bước để xây dựng ứng dụng đọc sách trên điện thoại Android, sử dụng ngôn ngữ lập trình Java và XML (View Binding), chạy được từ Android API 21 trở lên.

Tên ứng dụng: BookReaderPro

Yêu cầu tính năng:
1. Màn hình Splash và màn hình đăng nhập/đăng ký (Firebase Authentication).
2. Trang chủ hiển thị danh sách sách (RecyclerView).
3. Chức năng tìm kiếm sách theo tên/tác giả.
4. Xem nội dung sách ở định dạng EPUB hoặc PDF (sử dụng thư viện open source như epubreader hoặc PDFView).
5. Đánh dấu trang, lưu tiến trình đọc.
6. Quản lý thư viện cá nhân (sách đã tải và đang đọc).
7. Đồng bộ dữ liệu với Firebase Firestore.
8. Giao diện hỗ trợ chế độ sáng/tối.
9. Tuân thủ nguyên tắc Clean Architecture và MVVM.

Yêu cầu kỹ thuật:
- Ngôn ngữ: Java
- Layout: XML
- Data Binding: ViewBinding
- Cơ sở dữ liệu: Firebase Firestore + SQLite (cache offline)
- Thư viện gợi ý: Glide (hiển thị ảnh bìa), EpubReader, PDFView, Material Components
- Tích hợp Gradle theo chuẩn Android Studio.

Nội dung bạn phải trả lời:
1. **Hướng dẫn từng bước** từ khởi tạo project → cấu hình Gradle → tạo package structure → viết code từng tính năng → chạy thử trên emulator.
2. Mô tả chi tiết kiến trúc thư mục và module (ví dụ: ui/, data/, model/, repository/, utils/).
3. Code mẫu cơ bản cho các phần chính (ví dụ: Adapter RecyclerView, ViewModel, đọc file EPUB).
4. **Hướng dẫn chi tiết tạo layout cho từng chức năng**:
   - Mô tả tên file layout, vị trí lưu trong thư mục `res/layout`.
   - Mỗi layout cần có cấu trúc XML đầy đủ (root view, component chính, id cho ViewBinding).
   - Ví dụ: `activity_login.xml` gồm TextInputEditText cho email, password; Button đăng nhập; link đăng ký.
   - Các layout item (RecyclerView item, dialog, empty state) phải kèm mô tả thuộc tính quan trọng (size, padding, margin, theme).
   - Layout hỗ trợ cả chế độ Light/Dark bằng `values-night`.
5. Cách kiểm thử ứng dụng trước khi release.
6. Đề xuất cải tiến nâng cao (ví dụ: đọc audiobook, ghi chú, highlight text).

# HƯỚNG DẪN CHI TIẾT CÁCH LÀM
