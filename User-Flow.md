# 🧭 User Flows

Phần này mô tả cách người dùng tương tác với **hai tính năng cốt lõi của EcoTrade** – đăng bài cho đồ cũ và tìm kiếm, liên hệ người cho.  
Các luồng thao tác được thiết kế hướng đến sự **đơn giản, trực quan và thân thiện** trên nền tảng di động.

---

## 📦 Đăng bài cho đồ cũ

### 🎯 Mục tiêu  
Giúp người dùng nhanh chóng đăng tải món đồ cũ họ muốn cho đi hoặc bán lại, đảm bảo thông tin rõ ràng và minh bạch.

### 🔄 Quy trình thao tác
[Người dùng đăng nhập]
↓
Chọn "Đăng bài mới"
↓
Nhập thông tin món đồ:

Tên, mô tả, tình trạng

Hình ảnh sản phẩm

Danh mục và vị trí
↓
Nhấn "Đăng bài"
↓
Hệ thống lưu thông tin và hiển thị bài đăng công khai

### 💡 Ghi chú
- Các trường thông tin bắt buộc: **Tên sản phẩm**, **Hình ảnh**, **Danh mục**.  
- Hệ thống có thể gợi ý vị trí tự động qua **Google Maps API**.  
- Bài đăng sẽ được **kiểm duyệt sơ bộ** trước khi hiển thị công khai (giai đoạn sau).  

---

## 🔍 Tìm kiếm & liên hệ người cho

### 🎯 Mục tiêu  
Giúp người dùng dễ dàng tìm kiếm đồ họ cần và kết nối trực tiếp với người đăng, đảm bảo an toàn và minh bạch trong trao đổi.

### 🔄 Quy trình thao tác
Mở ứng dụng EcoTrade
↓
Chọn tab "Tìm kiếm"
↓
Nhập từ khóa hoặc chọn danh mục
↓
(Lọc kết quả theo khoảng cách hoặc khu vực)
↓
Xem danh sách sản phẩm phù hợp
↓
Nhấn vào sản phẩm để xem chi tiết
↓
Nhấn "Chat ngay" để liên hệ người cho
↓
Trao đổi và hẹn giao đồ
↓
Sau khi hoàn tất:

Người đăng đánh dấu "Đã trao"

Người nhận có thể đánh giá độ uy tín

### 💡 Ghi chú
- Hệ thống **ưu tiên hiển thị sản phẩm gần vị trí người dùng**.  
- Cơ chế **“Đánh dấu đã trao”** giúp tăng tính minh bạch và tránh trùng lặp.  
- Tích hợp chat nội bộ qua **Firebase Realtime Database / Firestore Chat**.  

---

## ✅ Tổng kết  
Hai luồng chính trên đảm bảo người dùng có thể:
- **Đăng bài – Tìm kiếm – Trao đổi** một cách trơn tru;  
- Giữ được tính **an toàn, minh bạch và thân thiện**;  
- Phù hợp với mục tiêu của **EcoTrade** là xây dựng **cộng đồng tiêu dùng xanh và bền vững**.
