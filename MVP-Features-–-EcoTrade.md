## 🎯 Mục tiêu
Phần này trình bày các **tính năng cốt lõi (Minimum Viable Product - MVP)** của ứng dụng EcoTrade.  
Mục tiêu của phiên bản MVP là xây dựng **một sản phẩm có thể sử dụng được ngay**, thể hiện rõ giá trị cốt lõi:  
> "Giúp người dùng mua bán và trao đổi đồ cũ một cách nhanh chóng, an toàn và minh bạch."

Các tính năng dưới đây được lựa chọn dựa trên:
- Kết quả khảo sát hành vi người dùng (51 phản hồi)
- Nghiên cứu thị trường và so sánh với các nền tảng hiện có
- Mức độ tác động (impact) và độ phức tạp khi triển khai (effort)

---

## 🚀 Danh sách tính năng MVP

| **Tính năng** | **Mô tả** | **Lý do chọn / Mục tiêu** |
|----------------|------------|----------------------------|
| 🛒 **Đăng bài cho đồ** | Người dùng có thể đăng bài kèm ảnh, mô tả, vị trí và tình trạng đồ dùng. | Là bước khởi đầu của mọi hoạt động trao đổi. Được 100% người khảo sát đánh giá là cần thiết. |
| 🔍 **Tìm kiếm & Lọc đồ** | Cho phép tìm kiếm theo danh mục, khoảng cách, tình trạng, hoặc từ khóa. | Giúp người dùng tiết kiệm thời gian tìm đồ phù hợp, giải quyết vấn đề “khó kết nối / khó tìm” trong khảo sát. |
| 💬 **Chat trực tiếp giữa người cho và người nhận** | Tích hợp nhắn tin nội bộ trong ứng dụng. | Tăng tính kết nối, minh bạch và giảm rủi ro lừa đảo khi giao dịch. |
| ✅ **Đánh dấu “Đã trao”** | Sau khi tặng đồ, người cho có thể đánh dấu để ẩn bài. | Tránh tin trùng, giúp giữ thông tin minh bạch và chính xác hơn. |
| ⚠️ **Báo cáo vi phạm & Hệ thống đánh giá uy tín** | Người dùng có thể báo cáo bài vi phạm và đánh giá người dùng khác. | Tăng tính an toàn, xây dựng niềm tin trong cộng đồng EcoTrade. |

---

## 🧭 Impact–Effort Matrix

Ma trận dưới đây được sử dụng để xác định **mức độ ưu tiên triển khai** của các tính năng dựa trên tác động (impact) và độ phức tạp (effort).

| | **Effort thấp (Dễ làm)** | **Effort cao (Phức tạp hơn)** |
|----------------|-------------------------------|-------------------------------|
| **Impact cao** | 🟩 Đăng bài cho đồ <br> 🟩 Tìm kiếm & lọc đồ <br> 🟩 Chat trực tiếp | 🟦 Báo cáo vi phạm & đánh giá uy tín |
| **Impact thấp** | 🟨 Đánh dấu “Đã trao” | 🟥 Các tính năng mở rộng khác (bản đồ, điểm thưởng, v.v.) |

📌 **=>** Giai đoạn MVP sẽ ưu tiên các tính năng nằm trong nhóm **High Impact – Low Effort** (ô màu xanh lá).

*(Bạn có thể chèn hình ma trận minh họa nếu có, ví dụ: `impact-effort-ecotrade.png`)*

---

## 🧩 Lộ trình triển khai MVP (Dự kiến)

| **Giai đoạn** | **Thời gian (dự kiến)** | **Công việc chính** |
|----------------|--------------------------|----------------------|
| Sprint 1 | Tuần 1–2 | Thiết lập môi trường dev, tạo UI đăng bài và lưu dữ liệu. |
| Sprint 2 | Tuần 3–4 | Phát triển tính năng tìm kiếm, lọc, hiển thị danh sách đồ. |
| Sprint 3 | Tuần 5–6 | Tích hợp chat, đánh dấu “đã trao”. |
| Sprint 4 | Tuần 7 | Hoàn thiện hệ thống báo cáo & đánh giá, kiểm thử và release MVP. |

---

## ✅ Tổng kết
Phiên bản **MVP của EcoTrade** sẽ tập trung vào **5 tính năng chính**:

1. Đăng bài cho đồ  
2. Tìm kiếm & lọc đồ  
3. Chat trực tiếp  
4. Đánh dấu “Đã trao”  
5. Báo cáo vi phạm & đánh giá uy tín  

Những tính năng này đảm bảo người dùng có thể:
- Dễ dàng đăng và tìm đồ cũ  
- Giao tiếp trực tiếp, minh bạch và an toàn  
- Tin tưởng vào nền tảng nhờ cơ chế xác minh cơ bản  

Đây là nền tảng quan trọng để phát triển các phiên bản tiếp theo (Beta, Final Presentation).
