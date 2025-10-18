Trello Clone - Frontend (React.js)

🚀 Kho lưu trữ Backend: [Link đến GitHub Backend của bạn](https://github.com/lmt12335channel/trello-clone-backend)

✨ Tính năng nổi bật

Quản lý bảng trực quan: Tạo, xem, và quản lý các bảng công việc.

Kéo và thả (Drag & Drop): Dễ dàng di chuyển các thẻ (card) giữa các cột (column) và sắp xếp lại vị trí của các cột.

Tạo và xóa động: Thêm cột mới và thẻ mới một cách linh hoạt, cũng như xóa chúng khi không cần thiết.

Giao diện đáp ứng (Responsive): Hoạt động tốt trên nhiều kích thước màn hình.

Chế độ Sáng/Tối/Hệ thống: Tự động thay đổi giao diện dựa trên cài đặt của người dùng.

Cập nhật thời gian thực: Tương tác với backend API để lưu trữ dữ liệu một cách bền bỉ.

🛠️ Công nghệ sử dụng

Thư viện chính: React.js

UI Framework: Material UI

Quản lý State: React Hooks (useState, useEffect)

Gọi API: Axios hoặc Fetch API

Kéo và thả: Thư viện (ví dụ: react-beautiful-dnd) hoặc API gốc.

🏁 Bắt đầu

Làm theo các bước sau để chạy phần frontend trên máy của bạn.

Yêu cầu

Node.js (phiên bản 14 trở lên)

npm hoặc yarn

Cài đặt

Clone kho lưu trữ:

git clone [https://github.com/lmt12335channel/trello-clone-frontend.git](https://github.com/lmt12335channel/trello-clone-frontend.git)
cd trello-clone-frontend


Cài đặt các gói phụ thuộc:

npm install


Thiết lập biến môi trường:
Tạo một tệp .env.local ở thư mục gốc và định cấu hình URL của backend API.

# .env.local
REACT_APP_API_URL=http://localhost:8017


Chạy máy chủ phát triển:
Lưu ý: Đảm bảo rằng máy chủ backend đã được khởi động trước.

npm start


Mở http://localhost:3000 trên trình duyệt của bạn để xem kết quả.
