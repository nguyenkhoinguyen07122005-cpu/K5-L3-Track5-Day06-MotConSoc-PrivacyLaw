# Charter quản trị dữ liệu CaseCo · v0 · Nhóm …

> Charter này lớn dần qua 13 ngày. Chép các mục đã nộp ở Checkpoint 1 (Ngày 2–5) từ fork Ngày 5, kể cả phần sửa theo phản hồi. Ngày 6 điền mục "Bảo vệ dữ liệu cá nhân". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

- Cơ sở pháp lý cho ba hoạt động xử lý chính: (1) dữ liệu chuyến để đặt xe, ghép tài xế và tính cước dựa trên thỏa thuận dịch vụ theo Luật 91/2025, Điều 19 khoản 1; (2) tiếp thị SMS dựa trên đồng ý riêng, tự nguyện và có thể rút lại theo Điều 9, không gửi nếu chưa bật lựa chọn; (3) hóa đơn/chứng từ kế toán dựa trên nghĩa vụ lưu trữ theo pháp luật chuyên ngành, Luật Kế toán 2015, Điều 41. Mỗi mục đích phải được ghi thành dòng riêng trong catalog.
- Cách xin, lưu bằng chứng và cho rút đồng ý: thông báo trước về loại dữ liệu, mục đích, bên nhận, thời hạn và cách rút; mỗi mục đích có lựa chọn riêng, mặc định tắt; lưu nội dung phiên bản, thời điểm, hành động, chủ thể và kênh; cho rút qua ứng dụng hoặc kênh hỗ trợ tương đương; không coi im lặng/tiếp tục dùng là đồng ý.
- Quy trình yêu cầu của chủ thể: nhận qua ứng dụng, email hoặc tổng đài; xác minh ở mức tối thiểu; DPO điều phối, owner nghiệp vụ xử lý tại hệ thống mình quản lý, Data Engineering/IT là custodian thực thi kỹ thuật; phản hồi trong 2 ngày làm việc và thực hiện theo thời hạn Nghị định 356/2025, Điều 5 (15 ngày với rút đồng ý/hạn chế/phản đối; 10 ngày với xem/sửa/cung cấp; 20 ngày với xóa; thời hạn phối hợp bên xử lý/bên thứ ba lần lượt 20/15/30 ngày). Dùng `ngay-06/ban-do-muc-dich.csv` và lineage để xác định nơi phải xử lý.
- Các chặng chuyển dữ liệu ra nước ngoài đã nhận diện trong DPIA: app tài xế → FaceCheck Singapore; kho tài xế → backup vùng Singapore; SDK phân tích chưa rõ nơi lưu, tạm đánh dấu cần xác minh. Hồ sơ đánh giá tác động chuyển dữ liệu phải hoàn thành theo Nghị định 356, Điều 18 và gửi cơ quan chuyên trách trong thời hạn 60 ngày theo Luật 91, Điều 20; không chuyển trước khi xác minh bên nhận, hợp đồng và biện pháp bảo vệ.
- DPIA FaceCheck/SafeScore đã lập tại `ngay-06/dpia.md`, kết luận DUNG triển khai hiện trạng; rủi ro còn lại cao nhất 4/9 ở quyết định tự động bất lợi. Owner ký dự kiến: Giám đốc Vận hành tài xế; DPO rà soát. Chỉ đánh giá lại để triển khai khi đáp ứng điều kiện về căn cứ pháp lý, giảm thu thập, quyền khiếu nại, lưu giữ và chuyển dữ liệu.
- Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ/công bố: bảng lab 12 dòng đạt k=3, l=1 nhưng vẫn có nhóm đồng nhất điểm đến; không dùng cấu hình này cho công bố thực tế. Mục tiêu mặc định cho công bố là k≥5, l≥2, gộp/ẩn nhóm dưới 5 bản ghi, kiểm tra tái nhận diện và giới hạn truy vấn; với dữ liệu nhạy cảm cần cân nhắc nhiễu/DP và đánh giá rủi ro bổ sung. Ẩn danh không bảo vệ khỏi suy luận từ dữ liệu phụ trợ hoặc tái nhận diện khi ghép nguồn.
- Nhân sự bảo vệ dữ liệu cá nhân: DPO/Người phụ trách bảo vệ dữ liệu cá nhân do Ban điều hành chỉ định; người nhận báo cáo vi phạm là DPO và đầu mối cơ quan chuyên trách theo quy trình sự cố. Khi lộ dữ liệu nhạy cảm, thông báo chủ thể trong 72 giờ, gửi thông báo cơ quan theo Mẫu 08 và lưu hồ sơ ít nhất 5 năm sau khắc phục theo Nghị định 356, Điều 28–29. Bên xử lý phải báo CaseCo ngay theo SLA hợp đồng.
