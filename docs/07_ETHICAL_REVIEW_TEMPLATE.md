# 07. Đánh giá đạo đức

> Ví dụ đã điền: [07_ETHICAL_REVIEW_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/07_ETHICAL_REVIEW_TEMPLATE.md)

| Mục đích | Sàng lọc sớm quyền dùng dữ liệu, rồi đánh giá đầy đủ |
|---|---|
| Chuẩn đầu ra | CLO7 |
| Hạn | Phần A: M2; phần B: M4 |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Phần A. Sàng lọc

**Có dữ liệu về người không** (loại dữ liệu)

Có — dữ liệu cảm biến quán tính (IMU) đeo ở thắt lưng thu thập từ 38 đối tượng tham gia

**Quyền sử dụng và chấp thuận** (giấy phép, hội đồng đạo đức, chấp thuận tham gia)

Sử dụng bộ dữ liệu chuẩn SisFall theo quy định/điều khoản cấp phép nghiên cứu học thuật của bộ dữ liệu gốc

**Nguy cơ định danh** (biến có thể tái định danh và cách xử lý)

Thấp — dữ liệu gốc đã được ẩn danh theo mã đối tượng (SA01–SA23, SE01–SE15) và không chứa họ tên, địa chỉ, số định danh cá nhân hay hình ảnh/âm thanh nhận diện trực tiếp.

## Phần B. Đánh giá đầy đủ

**Riêng tư và bảo mật** (biện pháp đã thực hiện theo quy định áp dụng)

Kho lưu trữ mã nguồn và tài liệu giữ ở chế độ Private; không đẩy dữ liệu thô SisFall, tệp đặc trưng chứa thông tin phân nhóm cá nhân nhạy cảm, thông tin đăng nhập hay khóa API lên GitHub.

Chỉ giữ khóa nhóm ẩn danh (subject_id) phục vụ chia tách độc lập theo đối tượng (StratifiedGroupKFold, hold-out, LeaveOneGroupOut) và bootstrap cấp đối tượng; không bổ sung siêu dữ liệu nhân khẩu học định danh.

**Công bằng và sai lệch** (kết quả theo phân nhóm, giới hạn cỡ mẫu phân nhóm)

Phân bố trên tập Train cửa sổ 5 s (5.117 mẫu) lệch rõ giữa các nhóm: nhị phân lệch $2.80\times$ (ADL: 3.769 vs. Fall: 1.348) và group_map lệch $15.97\times$ (W: 1.437 vs. BHF/LHF: 90 mẫu mỗi nhóm).Không kết luận tính công bằng hay độ tin cậy theo phân nhóm nhỏ (đặc biệt BHF, LHF và từng cá thể ở LOSO) chỉ từ chỉ số gộp; cần báo cáo kèm khoảng tin cậy 95% theo đối tượng và kiểm đếm lỗi n_fn, n_fp.SMOTE dùng trong fold/train cho CV và hold-out có thể làm méo phân phối cục bộ ở lớp hiếm; riêng LOSO giữ compute_sample_weight("balanced") không SMOTE để giảm rủi ro nội suy chéo giữa các đối tượng chưa thấy.

**An toàn khi triển khai** (vai trò hỗ trợ, giám sát của người chuyên môn)

ệ thống XGBoost 177 đặc trưng chỉ mang tính hỗ trợ cảnh báo/nghiên cứu, không thay thế chẩn đoán y khoa, đánh giá nguy cơ té ngã lâm sàng hay quy trình cấp cứu trực tiếp.

Chưa có đánh giá hiệu chuẩn xác suất (Brier score/ECE), độ trễ thời gian thực, bộ nhớ biên hay kiểm chứng ngoài môi trường phòng thí nghiệm/vị trí đeo thắt lưng
## Tiêu chí đạt

- Phần A hoàn thành trước khi phân tích dữ liệu về người.

## Lỗi thường gặp

- Cho rằng bỏ tên là đã ẩn danh.
- Kết luận công bằng từ phân nhóm quá nhỏ.
