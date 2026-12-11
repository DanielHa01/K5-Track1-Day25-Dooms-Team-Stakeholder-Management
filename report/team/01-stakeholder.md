# Bài 1 · Sơ đồ stakeholder và chiến lược

> Nộp 1 ảnh hoặc 1 trang. Cá nhân liệt kê ít nhất 6 stakeholder, sau đó nhóm thống nhất.

## Ma trận ảnh hưởng – quan tâm

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | Giữ hài lòng: bộ phận an toàn thông tin. | Quản lý chặt: thủ trưởng đơn vị, trưởng phòng tổng hợp, trợ lý thủ trưởng và bộ phận CNTT/vận hành. |
| **Ảnh hưởng thấp** | Theo dõi: chưa xác định đối tượng cần theo dõi riêng trong phạm vi triển khai hiện tại. | Thông tin đầy đủ: cán bộ phòng tổng hợp và cán bộ các phòng ban chuyên môn. |

## Đánh giá và chiến lược

Ghi ít nhất 6 người; xác định Top 2 Champion và Top 2 người thận trọng hoặc Blocker khi có, và hành động cụ thể cho những người quan trọng. Ghi rõ nhãn Champion hoặc thận trọng / Blocker; người không nằm trong bảng có thể ghi ngắn thái độ và được/mất cạnh tên trong ma trận.

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| Thủ trưởng đơn vị | Quản lý chặt · Chưa xác nhận thái độ; mục tiêu Champion 1 | Được: thông tin điều hành kịp thời. Mất: rủi ro quyết định nếu báo cáo sai/sót. | Độ tin cậy của báo cáo và trách nhiệm phê duyệt. | PM trình phạm vi thử nghiệm 2 tháng, mục tiêu giảm thời gian ≥50%, độ chính xác ≥95%, quy trình người duyệt và điều kiện dừng; xin quyết định triển khai. | Trước thử nghiệm; báo cáo tiến độ hằng tuần. |
| Trưởng phòng tổng hợp | Quản lý chặt · Chưa xác nhận thái độ; mục tiêu Champion 2 | Được: giảm tổng hợp thủ công. Mất: công bố trí người kiểm tra và điều chỉnh quy trình. | Khối lượng kiểm sửa có làm mất lợi ích tiết kiệm thời gian không? | PM thống nhất đầu mối, biểu mẫu và lịch kiểm duyệt; đo thời gian thủ công và có AI trên báo cáo tương đương, tính cả công kiểm sửa. | Chốt trước thử nghiệm; rà kết quả hằng tuần. |
| Trợ lý thủ trưởng | Quản lý chặt · Chưa xác nhận thái độ; tiếp cận thận trọng 1 | Được: có nháp và nguồn để đối chiếu. Mất: công kiểm chứng và trách nhiệm nội dung trình. | Bỏ sót nhiệm vụ, sai số liệu hoặc cảnh báo không có nguồn. | PM cùng trợ lý chốt danh mục nội dung bắt buộc, bộ báo cáo đối chiếu và cách ghi lỗi; bố trí người kiểm duyệt 100% báo cáo trước sử dụng. | Trước báo cáo thử đầu tiên; kiểm tra từng báo cáo. |
| Bộ phận CNTT/vận hành | Quản lý chặt · Chưa xác nhận thái độ | Được: chuẩn hóa kết nối và phân quyền. Mất: tải tích hợp, vận hành và xử lý sự cố. | Khả năng tích hợp nguồn nội bộ, kiểm soát quyền và khôi phục khi có lỗi. | PM cùng CNTT rà nguồn, luồng xử lý và tài khoản; chốt người vận hành, đầu mối tạm dừng/khôi phục và kênh báo sự cố. | Trước kết nối; rà khi đổi nguồn hoặc cấu hình. |
| Bộ phận an toàn thông tin | Giữ hài lòng · Chưa xác nhận thái độ; tiếp cận thận trọng 2 | Được: kiểm soát luồng dữ liệu rõ ràng. Mất: công thẩm định, giám sát và xử lý sự cố. | Lộ dữ liệu hoặc người dùng truy cập nội dung vượt quyền. | PM gửi danh mục dữ liệu, sơ đồ truy cập và phương án xử lý/lưu trữ nội bộ để thẩm định; chỉ kết nối nguồn được phép; thống nhất giám sát mục tiêu 0 sự cố rò rỉ. | Trước cấp quyền/kết nối; khi đổi nguồn hoặc quyền. |
| Cán bộ tổng hợp và cán bộ chuyên môn | Thông tin đầy đủ · Chưa xác nhận thái độ | Được: giảm nhập/tổng hợp lặp, dễ truy nguồn. Mất: công chuẩn hóa dữ liệu, học công cụ và sửa nháp. | Dữ liệu bị hiểu sai, tăng việc nhập liệu hoặc khó sửa nội dung. | PM thu thập biểu mẫu và lỗi thường gặp; hướng dẫn cung cấp nguồn, kiểm tra nháp và gửi phản hồi; chuyển lỗi dữ liệu về đúng đầu mối chuyên môn. | Trước sử dụng; tổng hợp phản hồi hằng tuần. |
