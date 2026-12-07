# Tóm tắt DPIA (máy sinh)

```mermaid
flowchart LR
    n0["app_tai_xe"] ==>|"anh_khuon_mat, anh_cccd ⚠"| n1["facecheck_sg"]
    n1["facecheck_sg"] -->|"vector_khuon_mat, ket_qua_khop ⚠"| n2["kho_tai_xe"]
    n2["kho_tai_xe"] ==>|"anh_khuon_mat, vector_khuon_mat, ket_qua_khop, thoi_diem_que ⚠"| n3["backup_sg"]
    n0["app_tai_xe"] -->|"toa_do_gps, toc_do, gia_toc, tai_xe_id ⚠"| n2["kho_tai_xe"]
    n2["kho_tai_xe"] -->|"tai_xe_id, toa_do_gps, toc_do, gia_toc ⚠"| n4["safescore_model"]
    n4["safescore_model"] -->|"diem_an_toan, muc_uu_tien, tai_xe_id"| n2["kho_tai_xe"]
    n0["app_tai_xe"] ==>|"danh_ba_dien_thoai, danh_sach_ung_dung ⚠"| n5["sdk_analytics_unknown"]
    n2["kho_tai_xe"] -->|"tai_xe_id, diem_an_toan, muc_uu_tien, thu_nhap_tuan"| n6["hr_ops"]
```

Mũi tên đậm: ra nước ngoài · ⚠: có dữ liệu nhạy cảm

- Dữ liệu nhạy cảm trong luồng: anh_cccd, anh_khuon_mat, danh_sach_ung_dung, toa_do_gps, vector_khuon_mat
- Ra nước ngoài: app_tai_xe → facecheck_sg (2 trường, nhạy cảm: anh_khuon_mat, anh_cccd)
- Ra nước ngoài: kho_tai_xe → backup_sg (9 trường, nhạy cảm: anh_khuon_mat, vector_khuon_mat, toa_do_gps)
- Ra nước ngoài: app_tai_xe → sdk_analytics_unknown (2 trường, nhạy cảm: danh_sach_ung_dung)
-   → cần hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài (báo cáo Mẫu số 09, nộp kèm Mẫu 01a/01b; Nghị định 356/2025, Điều 18), gửi cơ quan chuyên trách của Bộ Công an (A05) trong 60 ngày kể từ ngày đầu tiên chuyển (Luật 91, Điều 20)
- Thu thập nhưng không mục đích nào cần (tối thiểu hóa): không có
