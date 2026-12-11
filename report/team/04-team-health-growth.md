# Bài 4 · Team Health & Growth Plan

> Nộp kế hoạch 1 trang. Mỗi người chấm 1–5; nhóm so điểm và bàn chỗ lệch lớn nhất. Điểm từng người ở [phiếu nháp](../working/04-diem-ca-nhan.md).

## Hiện trạng
Cả bốn thành viên tự chấm. Thứ tự điểm: Hà Phan Đại Dương, Lê Quân Bảo, Lê Quang Linh, Vương Quang Thắng.

| Khía cạnh | Điểm từng người | Điểm trung bình | Thấp – cao | Ghi chú / bằng chứng |
| --- | --- | ---: | --- | --- |
| Chất lượng AI | 2, 2, 2, 2 | 2,0 | 2–2 | Agent chưa chạy trên báo cáo thật; chưa có bộ báo cáo đối chiếu nên mục tiêu chính xác ≥95% vẫn là giả thuyết ([Bài 2](02-pitch-raci.md)). |
| Tiến độ | 3, 3, 4, 4 | 3,5 | 3–4 | Bài 1–3 xong đúng mốc lab (commit TV1–TV3), nhưng phạm vi, nguồn dữ liệu và người duyệt dự án chưa chốt. Dương (PM) và Bảo chấm 3 theo mốc dự án; Linh (thiết kế AI) và Thắng chấm 4 theo phần việc lab hoàn thành đúng hạn. |
| Tinh thần team | 3, 3, 3, 3 | 3,0 | 3–3 | Bàn giao Bài 1 → 2 → 3 trơn tru, có góp ý rà chéo. Phân công mới chốt miệng; TEAM.md thiếu thông tin TV4 đến cuối buổi. |
| Tốc độ ra sản phẩm | 2, 2, 2, 2 | 2,0 | 2–2 | Chưa có bản chạy thử cho người dùng; chưa có đầu mối vận hành chuyên trách để kết nối nguồn ([Bài 3](03-ai-team.md): vai trò "có/thiếu"). |

**Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:** Lệch nhiều nhất ở **Tiến độ (3–4)**. Dương (PM) và Bảo chấm 3 theo mốc dự án còn chờ duyệt; Thắng chấm 4 theo mốc bài lab hoàn thành đúng hạn; Linh (thiết kế AI) chấm 4 theo phần việc Bài 3 hoàn thành đúng hạn. Nhóm thống nhất từ nay đo tiến độ bằng **mốc dự án** (quyết định duyệt, nguồn được phép, báo cáo thử đầu tiên), không chỉ bằng số tài liệu đã viết. Chất lượng AI và tốc độ cùng thấp (2,0), tinh thần team là 3,0.

## Kế hoạch 30 ngày

| 2–3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| Tiến độ dự án phụ thuộc quyết định chưa chốt | Tuần 1: trình thủ trưởng hồ sơ phạm vi, nguồn, người kiểm duyệt và điều kiện dừng; gửi danh mục nguồn và sơ đồ quyền cho an toàn thông tin. Cập nhật bảng mốc dự án mỗi tuần. | Hà Phan Đại Dương (PM) | Có ý kiến duyệt bằng văn bản của thủ trưởng; danh sách nguồn được an toàn thông tin xác nhận; thái độ dự đoán ở Bài 1 được xác minh qua trao đổi trực tiếp. |
| Chất lượng AI chưa đo được | Tuần 1–2: lập bộ đối chiếu từ 20 báo cáo đã ban hành, đo thời gian làm thủ công làm mức gốc. Tuần 3–4: chạy agent trên bộ này, chấm số ý đúng nguồn / tổng số ý, phân loại lỗi (sai số, sót, không nguồn). | Lê Quang Linh (kỹ thuật AI) · trợ lý thủ trưởng chấm | Bộ 20 báo cáo được trợ lý xác nhận; báo cáo tuần đầu có độ chính xác đo được và danh sách lỗi theo loại. |
| Tinh thần và tốc độ: trở ngại nêu muộn, thiếu người vận hành | Họp 15 phút mỗi tuần rà trở ngại, ghi người xử lý và mốc vào biên bản; xin CNTT cử đầu mối vận hành để dựng môi trường thử. Ngày 30 cả 4 người chấm lại Team Health. | Vương Quang Thắng | 4 biên bản tuần, mỗi trở ngại có người và mốc; có đầu mối CNTT được cử; điểm chấm lại đủ 4 người, so được với lần này. |

- **Một năng lực cần nâng cho một vai trò:** Kỹ sư AI của team (Lê Quang Linh), trục **Technical**. Hiện ở **L1 · AI Literate**: dùng được LLM và viết prompt, chưa từng xây bộ đánh giá hay truy xuất nguồn. Hướng tới **L2 · AI Practitioner**: tự thiết kế và chạy bộ đánh giá độ chính xác theo nguồn, đọc lỗi để sửa agent. Hoạt động: xây bộ đối chiếu 20 báo cáo, chấm hai lượt cùng trợ lý thủ trưởng để thống nhất cách chấm, rà phân loại lỗi mỗi tuần với PM. Đây là mức hướng tới, không cam kết đạt L2 trong 30 ngày.
- **Một vị trí cần tuyển hoặc hỗ trợ:** **Kỹ sư tích hợp / vận hành**, hợp tác với CNTT, khoảng nửa thời gian trong pilot. Lý do: tốc độ ra sản phẩm chỉ 2,0 vì chưa ai kết nối nguồn, cấp quyền và giữ cơ chế tạm dừng/khôi phục; RACI đã giao dòng tạm dừng cho "kỹ sư vận hành" nhưng chưa có người. Vị trí kỹ sư AI (ưu tiên 1 ở Bài 3) tạm được đáp ứng bằng năng lực nâng ở trên; vị trí vận hành thì nhóm không tự bù được, nên cần hỗ trợ ngay trong 30 ngày.
