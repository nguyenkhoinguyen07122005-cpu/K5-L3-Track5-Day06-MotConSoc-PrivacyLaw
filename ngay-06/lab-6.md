# Lab 6 · Ghi kết quả · Người thực hiện: Nguyễn Khôi Nguyên · MSSV 2A202603453

## Chu trình 1 · Cơ sở pháp lý

- Vấn đề cần cân nhắc kỹ: H7. Kết luận sau khi chữa: nếu số chuyến đã tổng hợp thực sự không thể nhận diện lại cá nhân thì dữ liệu đầu ra không còn là dữ liệu cá nhân; phải kiểm tra nguy cơ tái nhận diện trước khi công bố.
- Một việc cùng dữ liệu nhưng khác mục đích thì khác kết luận: H1 (vị trí để ghép chuyến/tính cước) và H5 (bán lịch sử chuyến cho bảo hiểm định giá phí). Cùng lịch sử/vị trí chuyến nhưng mục đích và bên nhận khác nhau.
- Màn hình đồng ý duy nhất hợp lệ: B. Màn hình C hỏng ở tính tự nguyện vì tài xế từ chối sẽ không nhận được chuyến; A gộp mục đích và coi tiếp tục sử dụng là đồng ý; D bật sẵn, không có hành động khẳng định và rút qua email quá khó.

## Chu trình 2 · Yêu cầu của chủ thể

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in | Đánh giá cá nhân |
|---|---|---|---|
| Y02 (xóa) | 05/12/2026 (30 ngày vì có bên xử lý/bên thứ ba) | Hoàn thành 04/12, đúng hạn; phản hồi 12/11 trễ 3 ngày so với hạn 09/11 | Có, nhưng phải xóa ở mọi hệ thống/bên nhận thuộc phạm vi, trừ chứng từ kế toán phải giữ |
| Y05 (phản đối dùng để huấn luyện) | 12/12/2026 (15 ngày) | Chưa hoàn thành; phản hồi 02/12 trễ 1 ngày so với hạn 01/12 | Có; phải dừng dùng và loại dữ liệu khỏi tập huấn luyện |
| Y06 (rút đồng ý tiếp thị) | 23/12/2026 (20 ngày do có bên xử lý) | Chưa phản hồi; đã quá hạn phản hồi 1 ngày làm việc tính đến 08/12 | Có; phải dừng tiếp thị ở CRM và công cụ SMS, đồng thời báo bên xử lý |
| Y08 (xóa) | 30/12/2026 (30 ngày vì có bên xử lý/bên thứ ba) | Chưa hoàn thành; còn hạn tại ngày máy tính xét 08/12 | Có; xử lý tất cả bản sao và xác định phần phải giữ theo luật |

- Bản sao mà lineage cho thấy nhưng bản đồ ban đầu không có: `file_excel_doi_tac`, bản Excel nhân viên xuất từ kho phân tích gửi đối tác bảo hiểm tháng 9/2026. Đã bổ sung vào bản đồ với mục đích KHAC, cơ sở KHONG_CO và không có căn cứ giữ.
- Khách Y02 đòi xóa, hệ thống phải giữ lại: `he_thong_ke_toan` chỉ giữ hóa đơn/chứng từ thuộc diện lưu theo Luật Kế toán 2015, Điều 41; phải hạn chế truy cập và không tiếp tục dùng cho tiếp thị/phân tích. Các bản sao khác, gồm file Excel gửi đối tác, phải được xử lý/xóa theo phạm vi yêu cầu.

## Chu trình 3 · k-ẩn danh

- Quy tắc khái quát cho bảng 12 dòng: tuổi theo khoảng 10 năm; giữ quận và giới tính; k mục tiêu = 3, l mục tiêu = 1. Máy in: 12 dòng, 4 nhóm, k = 3, l = 1, bỏ 0 dòng.
- Rủi ro suy luận vẫn còn dù đã 3-ẩn danh: nhóm tuổi 30–39, Quận 3, nữ có ba người nhưng cùng điểm đến “Bệnh viện Ung bướu”; l=1 nghĩa là biết nhóm vẫn suy ra cùng một loại điểm đến. Mục tiêu lab chỉ đặt l≥1, nên kết quả đạt k nhưng không chống được suy luận đồng nhất này.

## Lab 6 · DPIA

- Số chặng ra nước ngoài máy tìm được: 3 (2 chặng được đặc tả xác nhận: API FaceCheck Singapore và backup Singapore; 1 chặng SDK chưa rõ nơi lưu, tạm coi ngoài Việt Nam để kiểm tra thận trọng) · trường thu thừa sau khi đối chiếu mục đích: `danh_ba_dien_thoai`, `danh_sach_ung_dung`, `ho_ten` nếu đã có `tai_xe_id`, `thoi_diem_quet` ngoài nhật ký tối thiểu, `anh_cccd` ở các lần quét sau xác minh ban đầu; GPS/tốc độ/gia tốc ngoài chuyến cũng phải loại hoặc giới hạn.
- Rủi ro còn lại cao nhất sau biện pháp: 4/9 (quyết định tự động bất lợi) · kết luận trong `dpia.md`: DUNG triển khai hiện trạng; chỉ xem xét lại khi đáp ứng đủ điều kiện kiểm soát, căn cứ pháp lý, giảm thu thập, chuyển dữ liệu và quyền khiếu nại. Script không báo trường thu thừa vì P6 đã khai báo hai trường SDK; tuy nhiên P6 đang có `KHONG_CO`, nên việc thu danh bạ/danh sách ứng dụng vẫn phải dừng, không được coi là đã hợp pháp chỉ vì có dòng trong bảng mục đích.
- Câu hỏi cần gửi Pháp chế: FaceCheck có căn cứ nào ngoài sự đồng ý để xử lý sinh trắc bắt buộc khi tài xế từ chối sẽ mất quyền nhận chuyến; và SafeScore có thể dùng dữ liệu vị trí/cảm biến theo Điều 19 trong phạm vi nào mà không biến thỏa thuận dịch vụ thành sự đồng ý ép buộc?

**Kết luận:** Đã hoàn thiện các file theo đặc tả và chạy kiểm tra hình thức; các điểm pháp lý được đánh dấu cần Pháp chế xác nhận trước khi CaseCo triển khai thực tế.

## Ghi chú nguồn và giới hạn

Kết luận H1–H8, đồng ý A–D, thời hạn yêu cầu và hồ sơ chuyển dữ liệu được đối chiếu theo `docs/handouts/16-huong-dan-lab-6.md`, các file giả lập trong `du-lieu/` và script của repo. Nội dung là bài tập mô phỏng, không phải tư vấn pháp lý.
