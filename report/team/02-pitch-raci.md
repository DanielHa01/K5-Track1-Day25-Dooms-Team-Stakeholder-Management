# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- Người / vai trò: Thủ trưởng đơn vị, người duyệt thử nghiệm và quyết định dùng chính thức (Bài 1: Quản lý chặt, mục tiêu Champion 1).
- Mối lo chính: báo cáo AI soạn có thể sai số liệu hoặc sót nhiệm vụ. Thủ trưởng chỉ đạo dựa trên báo cáo trình lên, nên sai sót lọt qua sẽ thành quyết định điều hành sai mà thủ trưởng vẫn chịu trách nhiệm phê duyệt.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Xin thủ trưởng duyệt thử nghiệm AI Reporting Agent trong 2 tháng: agent chỉ soạn nháp báo cáo ngày, tuần, tháng từ nguồn được bộ phận an toàn thông tin cho phép, và 100% bản nháp có người kiểm duyệt trước khi trình.
- **Lý do:** Cán bộ bớt việc gom số liệu để dành thời gian kiểm tra. Mỗi ý có liên kết về văn bản gốc, chỗ thiếu hoặc mâu thuẫn được đánh dấu, nên người duyệt đối chiếu nhanh hơn. Điều kiện dừng giới hạn rủi ro trong 2 tháng.
- **Bằng chứng:** Chưa có số đo. Hai tuần đầu đo thời gian làm thủ công trên báo cáo thật làm mức gốc, sau đó đo trên báo cáo tương đương có agent, tính cả công kiểm sửa. Độ chính xác bằng số ý đúng nguồn chia tổng số ý, người duyệt chấm trên bộ báo cáo đối chiếu. Mục tiêu: giảm thời gian ≥50%, chính xác ≥95%, 0 sự cố rò rỉ; PM báo cáo thủ trưởng hằng tuần.
- **Việc cần quyết định:** Trước ngày bắt đầu thử nghiệm, thủ trưởng duyệt phạm vi và nguồn dữ liệu, chỉ định người kiểm duyệt (đề xuất trợ lý thủ trưởng và trưởng phòng tổng hợp), và đồng ý điều kiện dừng: dừng ngay khi có truy cập vượt quyền hoặc rò rỉ; dừng loại báo cáo liên quan nếu độ chính xác dưới 95% hai tuần liền hoặc có sai sót lọt qua kiểm duyệt.

**Phản biện có khả năng gặp:** "AI đưa số sai vào báo cáo, tôi chỉ đạo theo đó thì ai chịu trách nhiệm?"

**Câu trả lời:** Trách nhiệm giữ như hiện nay: người kiểm duyệt được chỉ định duyệt từng bản trước khi trình, số liệu không có liên kết nguồn không được đưa vào. Nếu sai sót lọt qua, PM dừng loại báo cáo đó, báo thủ trưởng trong ngày và chỉ chạy lại khi bộ đối chiếu đạt lại ≥95%.

## RACI · 5–6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: tham vấn · I: thông báo. Mỗi dòng đúng một A, ít nhất một R; AI không là A. Với việc của dự án, R và A thuộc team; stakeholder chỉ là A ở quyết định thuộc quyền của họ và cần được xác nhận.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Duyệt phạm vi thử nghiệm 2 tháng, nguồn dữ liệu và người kiểm duyệt | PM (Hà Phan Đại Dương) chuẩn bị hồ sơ | Thủ trưởng đơn vị (thẩm quyền của thủ trưởng, cần xác nhận) | Bộ phận an toàn thông tin, trưởng phòng tổng hợp | Bộ phận CNTT/vận hành, cán bộ tổng hợp |
| Lập bộ báo cáo đối chiếu và danh mục nội dung bắt buộc | Kỹ sư AI của team | PM (Hà Phan Đại Dương) | Trợ lý thủ trưởng, trưởng phòng tổng hợp | Thủ trưởng đơn vị |
| Kết nối nguồn được phép và cấu hình phân quyền | Kỹ sư vận hành của team | PM (Hà Phan Đại Dương) | Bộ phận an toàn thông tin, bộ phận CNTT/vận hành | Trợ lý thủ trưởng, cán bộ chuyên môn |
| Đo thời gian, độ chính xác, ghi lỗi và báo cáo tuần | Kỹ sư AI của team | PM (Hà Phan Đại Dương) | Trưởng phòng tổng hợp | Thủ trưởng đơn vị |
| Tạm dừng hệ thống khi có truy cập vượt quyền, rò rỉ hoặc sai sót lọt qua kiểm duyệt | Kỹ sư vận hành của team | PM (Hà Phan Đại Dương) | Bộ phận CNTT/vận hành (thống nhất trước cách dừng và khôi phục) | Thủ trưởng đơn vị, bộ phận an toàn thông tin, trợ lý thủ trưởng |
| Xin quyết định dùng chính thức sau 2 tháng | PM (Hà Phan Đại Dương) lập hồ sơ kết quả | Thủ trưởng đơn vị (thẩm quyền của thủ trưởng, cần xác nhận) | Trưởng phòng tổng hợp, trợ lý thủ trưởng, bộ phận an toàn thông tin | Bộ phận CNTT/vận hành, cán bộ tổng hợp và chuyên môn |

Thủ trưởng chỉ là A ở hai quyết định thuộc thẩm quyền; các việc còn lại do team làm và PM chịu trách nhiệm cuối. C được hỏi trước khi làm, I được báo sau: khi gặp điều kiện dừng, kỹ sư vận hành dừng ngay rồi báo thủ trưởng, an toàn thông tin và trợ lý, không chờ ý kiến.

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/02-pitch-ca-nhan.md).
