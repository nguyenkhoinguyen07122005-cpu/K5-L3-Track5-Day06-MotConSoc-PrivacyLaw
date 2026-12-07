# DPIA · FaceCheck và SafeScore · hhóm chưa xác nhận

> Bản đánh giá dựa trên đặc tả CaseCo v0.9 và dữ liệu giả lập trong repo. Các căn cứ chưa đủ chắc được đánh dấu cần Pháp chế xác nhận; không thay thế ý kiến pháp lý chính thức.

## 1 · Mô tả

- Tính năng làm gì, cho ai, từ khi nào: FaceCheck chụp mặt tài xế đầu mỗi ca, gửi ảnh và ảnh CCCD tới FaceCheck Pte. Ltd. tại Singapore để đối chiếu; SafeScore thu GPS, tốc độ và gia tốc để tính điểm lái xe hằng tuần, xếp ưu tiên chuyến và phục vụ thưởng/kỷ luật. Đối tượng là tài xế CaseCo; thời điểm triển khai dự kiến sau quý 3/2026, chưa có ngày go-live được xác nhận.
- Bên kiểm soát dữ liệu: CaseCo. Bên xử lý: FaceCheck Pte. Ltd. đối với API nhận diện; nhà cung cấp cloud backup và SDK phân tích là các bên xử lý/bên thứ ba cần xác minh hợp đồng, vai trò và địa điểm.
- Số tài xế bị ảnh hưởng (ước lượng): chưa có số liệu trong đặc tả; cần chủ sản phẩm cung cấp tổng số tài xế dự kiến tham gia và số tài xế hoạt động hằng tháng trước khi phê duyệt.

## 2 · Mục đích, loại dữ liệu và luồng

- Mục đích và trường dữ liệu chi tiết nằm trong `muc-dich.csv`; luồng nằm trong `luong-du-lieu.csv`; sơ đồ máy sinh tại `ket-qua/dpia-tom-tat.md`.
- Dữ liệu cá nhân nhạy cảm trong luồng:
  - `anh_khuon_mat`, `vector_khuon_mat`: dữ liệu sinh trắc học dùng nhận diện duy nhất một người.
  - `anh_cccd`: ảnh giấy tờ định danh có thể chứa thông tin nhạy cảm/định danh cao; chỉ dùng đối chiếu lần đầu nếu thật sự cần.
  - `toa_do_gps`: dữ liệu vị trí có thể phản ánh thói quen, nơi ở, nơi làm việc và hành trình của tài xế.
  - `danh_sach_ung_dung`: dữ liệu theo dõi hành vi trên không gian mạng theo danh mục trường; SDK bật mặc định và chưa chứng minh cần thiết.
- Có hai chặng ra nước ngoài đã được đặc tả xác nhận: app tài xế → API FaceCheck tại Singapore (ảnh mặt, ảnh CCCD); kho tài xế → dịch vụ sao lưu vùng Singapore. Chặng app → SDK phân tích được tạm đánh dấu nước ngoài vì chưa biết vị trí lưu; đây là giả định thận trọng, phải xác minh bằng tài liệu nhà cung cấp và kiểm tra cấu hình thực tế.

## 3 · Cần thiết và cân xứng

- Quét mặt mỗi ca là quá thường xuyên nếu không có dấu hiệu bất thường và tạo ra xử lý sinh trắc lặp lại. Phương án ít xâm phạm hơn: ràng buộc thiết bị/tài khoản, xác thực đa yếu tố hoặc mã xác minh; chỉ kiểm tra tăng cường khi có tín hiệu rủi ro cụ thể, có giải thích, kiểm tra thủ công và phương án thay thế không làm mất quyền nhận chuyến. hếu vẫn cần sinh trắc, phải có căn cứ riêng, đánh giá tính tự nguyện và cơ chế thay thế thực chất.
- Không gửi `anh_cccd` mỗi ca. Chỉ xem xét đối chiếu một lần trong quy trình tuyển/xác minh ban đầu; sau đó dùng mã định danh hoặc kết quả xác minh tối thiểu. Không lưu ảnh CCCD trong payload FaceCheck lâu hơn thời gian cần thiết.
- GPS mỗi giây kể cả khi không chở khách là không cần thiết cho mục đích tính an toàn chuyến. Chỉ bật thu vị trí khi tài xế đang thực hiện chuyến; giảm độ chi tiết/tần suất theo yêu cầu tính toán, không thu ngoài chuyến.
- Các trường thu thừa được xử lý như sau: tắt SDK hoặc loại `danh_ba_dien_thoai` và `danh_sach_ung_dung`; loại `anh_cccd` khỏi các lần quét sau lần xác minh ban đầu; bỏ `ho_ten` khỏi luồng phân tích nếu `tai_xe_id` đủ; giới hạn `thoi_diem_quet` ở nhật ký kiểm toán cần thiết; chỉ thu GPS/tốc độ/gia tốc theo chuyến và giảm tần suất gia tốc.
- Từ chối điều khoản cho phép FaceCheck dùng ảnh đã “ẩn danh hóa” để cải thiện mô hình. Điều khoản chưa chứng minh ảnh không thể tái nhận diện, đây là mục đích thứ cấp khác với xác minh tài xế. Yêu cầu cấm huấn luyện/tái sử dụng, xóa dữ liệu theo thời hạn, kiểm toán và chứng cứ xóa; nếu nhà cung cấp không chấp nhận thì không ký/không gửi dữ liệu.

## 4 · Chuyển ra nước ngoài

- Chặng 1: `app_tai_xe → facecheck_sg`, gửi `anh_khuon_mat` và `anh_cccd` tới máy chủ Singapore của FaceCheck.
- Chặng 2: `kho_tai_xe → backup_sg`, sao lưu hằng đêm sang vùng Singapore; cần xác nhận các trường thực tế được sao lưu, nhà cung cấp cloud và nhà thầu phụ.
- Chặng 3 chưa xác minh: `app_tai_xe → sdk_analytics_unknown`; SDK bên thứ ba thu danh bạ và danh sách ứng dụng, chưa có thông tin nơi lưu. Tạm coi là chặng ngoài Việt ham để không bỏ sót, nhưng phải xác minh data residency trước khi kết luận.
- Hồ sơ cần lập: hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài theo hghị định 356/2025, Điều 18 (báo cáo Mẫu số 09, kèm Mẫu 01a/01b theo hướng dẫn trong handout), hợp đồng xử lý dữ liệu, danh sách bên nhận/nhà thầu phụ, loại dữ liệu, mục đích, biện pháp bảo vệ và cơ chế xóa. Gửi cơ quan chuyên trách của Bộ Công an (A05) trong 60 ngày kể từ ngày đầu tiên chuyển theo Luật 91, Điều 20; không coi việc lập DPIA trong lab là đã hoàn thành hồ sơ chuyển dữ liệu.

## 5 · Quyền của tài xế

- Trước khi bật tính năng, tài xế phải được thông báo dễ hiểu về dữ liệu cụ thể (ảnh, vector, GPS, tốc độ, gia tốc), mục đích riêng biệt, cơ sở xử lý, bên nhận và quốc gia nhận, thời hạn lưu, cách rút đồng ý/phản đối, hậu quả của việc từ chối, logic điểm số, ảnh hưởng tới ưu tiên chuyến/thu nhập, quyền khiếu nại và đầu mối liên hệ. Không gộp FaceCheck, SafeScore, thưởng/kỷ luật và huấn luyện mô hình thành một lần đồng ý.
- Khiếu nại điểm an toàn hoặc khóa tài khoản sai: tiếp nhận trong ứng dụng tài xế và qua bộ phận Quan hệ đối tác tài xế; chuyển người rà soát độc lập với quyết định tự động. Phải cung cấp lý do, dữ liệu đầu vào chính, nhật ký quyết định; tạm dừng hậu quả bất lợi khi có dấu hiệu lỗi và hoàn tất rà soát trong thời hạn nội bộ đã công bố.
- Thời hạn đề xuất: ảnh đầu vào FaceCheck xóa trong 24 giờ sau đối chiếu; vector chỉ giữ khi còn mục đích xác minh hợp lệ và xóa khi tài xế chấm dứt/không còn căn cứ; kết quả khớp giữ trong thời gian cần cho kiểm toán và khiếu nại; GPS chi tiết giữ tối đa 30 ngày rồi tổng hợp/ẩn danh nếu cần phân tích; điểm an toàn giữ theo chu kỳ đánh giá đã công bố. Đây là đề xuất chính sách, phải được Pháp chế và chủ nghiệp vụ phê duyệt; dữ liệu bị legal hold chỉ giữ đúng phạm vi và thời hạn lệnh.
- Rút đồng ý hoặc phản đối: cung cấp kênh trong ứng dụng và kênh hỗ trợ tương đương; xác minh danh tính tối thiểu; ghi nhận thời điểm, mục đích và hệ thống nhận yêu cầu. Theo hghị định 356, Điều 5, phản hồi trong 2 ngày làm việc; thực hiện rút đồng ý/hạn chế/phản đối trong 15 ngày, hoặc 20 ngày nếu cần bên xử lý/bên thứ ba phối hợp. Báo FaceCheck/cloud/SDK ngay để dừng xử lý và xóa/hạn chế ở bản sao thuộc phạm vi; chỉ giữ phần có căn cứ luật khác và khóa sử dụng cho mục đích khác.
- Khi lộ ảnh, vector hoặc GPS: CaseCo thông báo tài xế bị ảnh hưởng trong 72 giờ kể từ khi phát hiện theo hghị định 356, Điều 29.1.a; thông báo cơ quan chuyên trách theo Mẫu 08 theo Điều 28; lưu hồ sơ vi phạm ít nhất 5 năm sau khi khắc phục theo Điều 29.1.c. FaceCheck và các bên xử lý phải báo CaseCo ngay khi phát hiện (đề xuất SLA hợp đồng tối đa 12 giờ), cung cấp phạm vi, loại/số lượng dữ liệu, thời điểm, nguyên nhân, hậu quả và biện pháp để CaseCo kịp hạn pháp lý.

## 6 · Kết luận

**Kết luận:** CHAP_NHAN_CO_DIEU_KIEN

- Điều kiện kèm theo: chưa triển khai FaceCheck bắt buộc hoặc SafeScore có tác động bất lợi cho tới khi Pháp chế xác nhận căn cứ cho từng mục đích; có phương án thay thế không sinh trắc; tắt SDK thu thừa; giới hạn GPS trong chuyến; ký hợp đồng cấm tái sử dụng dữ liệu; xác minh vùng lưu và hoàn tất hồ sơ chuyển dữ liệu; ban hành thời hạn lưu, cơ chế khiếu nại và rà soát con người.
- Rủi ro còn lại cao nhất: 4/9 đối với quyết định tự động bất lợi. Dù giảm từ 9 xuống 4 bằng rà soát thủ công và quyền khiếu nại, vẫn cần giám sát vì điểm số có thể sai và ảnh hưởng trực tiếp thu nhập. Rủi ro chuyển dữ liệu và lộ sinh trắc vẫn có hậu quả nghiêm trọng nên không chấp nhận triển khai nếu chưa hoàn thành điều kiện.
- Người ký (owner nghiệp vụ): Giám đốc Vận hành tài xế · Nhân sự bảo vệ dữ liệu: DPO/hgười phụ trách bảo vệ dữ liệu cá nhân do CaseCo chỉ định · Ngày: 07/12/2026.

