# Bài 3 · Thiết kế AI team

> Nộp 1 trang hoặc 1 slide gồm sơ đồ team và bảng thứ tự tuyển.

- **Giai đoạn dự án:** Lập kế hoạch và chạy thử nghiệm nội bộ trong 2 tháng; chưa có số đo thực tế, các mục tiêu còn là giả thuyết cần đo.
- **Kiến trúc:** **Kết hợp** — một nhóm AI cốt lõi thống nhất phạm vi, quy trình đánh giá và agent, đồng thời PM và người đại diện chuyên môn/an toàn được nhúng vào việc rà nội dung, dữ liệu, kiểm duyệt và điều kiện dừng.
- **Lý do:** Mô hình này đáp ứng cả nhu cầu phối hợp nhanh của pilot nhỏ và nhu cầu chuyên môn sâu về nguồn dữ liệu, kiểm soát truy cập và thẩm định báo cáo. Lợi ích là team cốt lõi ra nháp nhanh, thống nhất cách đo; hạn chế cần quản lý là tránh để đội AI tự quyết phạm vi, cách lưu dữ liệu hoặc điều kiện duyệt. Quyền và trách nhiệm cuối vẫn nằm ở thủ trưởng, PM, bộ phận an toàn thông tin và người kiểm duyệt con người.
- **Loại team theo Team Topologies:** **Stream-aligned team** làm chủ luồng giá trị AI Reporting Agent; **platform team** hỗ trợ nền tảng nguồn dữ liệu và vận hành; **enabling team** hướng dẫn kiểm thử, bảo mật và đo chất lượng.
- **Mục tiêu team sở hữu:** **Đầu ra:** agent soạn nháp báo cáo đúng nguồn, bộ dữ liệu đối chiếu, dashboard chỉ số và quy trình tạm dừng/khôi phục. **Phạm vi trách nhiệm:** từ tiếp nhận nguồn được phép, tạo nháp, phát hiện thiếu/trùng/mâu thuẫn, ghi truy xuất nguồn, đo chất lượng đến báo cáo kết quả và xin quyết định dùng chính thức; không phê duyệt hoặc ban hành báo cáo thay con người.

## Sơ đồ và vai trò

```mermaid
flowchart LR
    Exec["Thủ trưởng đơn vị<br/>Quyết định phạm vi và dùng chính thức"] --> PM["PM<br/>Stream-aligned · có"]
    PM --> AI["Kỹ sư AI · có"]
    PM --> Ops["Kỹ sư vận hành · có/thiếu"]

    AI --> Draft["Agent tạo bản nháp"]
    Ops --> Data["Nguồn nội bộ và phân quyền"]
    Data --> Draft

    PM --> Review["Trưởng phòng tổng hợp<br/>Trợ lý thủ trưởng<br/>Kiểm duyệt · nhúng"]
    Draft --> Review
    Review --> Exec

    Security["Bộ phận an toàn thông tin<br/>Platform/enabling · hỗ trợ"] --> Ops
    Security --> Stop["Tạm dừng · mục tiêu 0 rò rỉ"]
    Stop --> Exec

    Infra["Đội CNTT/vận hành<br/>Nền tảng · hỗ trợ"] --> Ops
    Infra --> Stop
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| PM / Product Owner (Hà Phan Đại Dương) | Có | Cần có | Chốt phạm vi, nguồn dữ liệu, thẩm quyền, mục tiêu đo và điều kiện dừng; lập hồ sơ xin quyết định dùng chính thức. |
| Kỹ sư AI / ML | Có ở mức năng lực trong team; thiếu đầu mối chuyên trách rõ ràng | Cần có ít nhất 1 vị trí chuyên trách hoặc hợp tác ổn định | Xây agent, bộ đối chiếu, truy xuất nguồn, phát hiện sai/mâu thuẫn; đo độ chính xác và nguyên nhân lỗi. |
| Kỹ sư tích hợp / MLOps / vận hành | Có ở mức vai trò chung trong RACI; thiếu năng lực chuyên trách và quy trình vận hành 24/7 | Cần có ít nhất 1 vị trí chuyên trách hoặc hỗ trợ CNTT | Kết nối nguồn được phép, phân quyền, giám sát, tạm dừng/khôi phục, quản lý cấu hình và nhật ký. |
| Người duyệt nghiệp vụ (trưởng phòng tổng hợp, trợ lý thủ trưởng) | Có vai trò; cần xác nhận thủ tục và người kiểm duyệt cụ thể | Cần có quy trình luân phiên và thay thế | Chấm bộ báo cáo đối chiếu, kiểm tra nguồn và nội dung, xác nhận báo cáo trước khi trình. |
| Trách nhiệm bảo mật / AI governance | Hỗ trợ từ bộ phận an toàn thông tin; chưa có vai trò sâu trong team | Cần có đầu mối bảo mật và phân loại rủi ro giữ vị trí thiết kế | Thẩm định nguồn/quyền, kiểm soát dữ liệu nhạy cảm, điều kiện dừng, nhật ký truy cập và xử lý sự cố. |
| Data Steward / Cán bộ chuyên môn | Dữ liệu lấy từ các phòng ban; thiếu người chuẩn danh mục và nguồn | Cần có một đầu mối dữ liệu theo từng nhóm báo cáo | Chuẩn hóa biểu mẫu, bảo đảm định nghĩa dữ liệu, xác nhận nguồn/đối tượng chịu trách nhiệm. |
| Thủ trưởng đơn vị | Có vai trò quyết định | Cần tiếp tục có; quy trình thẩm quyền không thay đổi theo AI | Duyệt phạm vi, chấp thuận pilot, giữ thẩm quyền ban hành/dùng chính thức và chịu trách nhiệm quyết định cuối. |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | **Kỹ sư AI / ML chuyên về đánh giá, truy xuất và tóm tắt có nguồn** | Ưu tiên tự tuyển nếu có nhân sự phù hợp; nếu pilot cần đẩy nhanh, thuê ngoài/hợp tác theo sprint 2 tháng | Đây là nút thắt đầu tiên vì mục tiêu chính xác ≥95%, phát hiện thiếu/mâu thuẫn và truy xuất nguồn quyết định chất lượng sản phẩm. Cần xếp trước để trong 2 tuần đầu xây được bộ đối chiếu, chạy báo cáo thật và có bằng chứng cải thiện thay vì chỉ lập kế hoạch. |
| 2 | **Kỹ sư tích hợp / MLOps / vận hành nội bộ** | Hợp tác với CNTT trước, sau đó cân nhắc thuê ngoài hoặc bổ sung nhân sự nội bộ | Nguồn dữ liệu và phân quyền là điều kiện kết nối pilot. Vị trí này cần thiết để triển khai nhanh, giám sát, ghi nhật ký, tạm dừng và khôi phục an toàn; thiếu vai trò này sẽ làm PM hoặc kỹ sư AI kiêm vận hành và tăng rủi ro. |
| 3 | **AI Governance / Security Liaison** | Hợp tác với bộ phận an toàn thông tin; bổ sung Data Steward hoặc nhân sự bảo mật nếu phạm vi mở rộng sau pilot | Sau khi AI có thể chạy thử, team cần một đầu mối chuyên trách thẩm định dữ liệu, phân quyền, nhật ký truy cập và sự cố. Vị trí này xếp sau hai vị trí kỹ thuật vì vai trò giao cắt với an toàn đã có người hỗ trợ; nhưng không thể bỏ qua trước khi kết nối nguồn thật hoặc xin dùng chính thức. |
