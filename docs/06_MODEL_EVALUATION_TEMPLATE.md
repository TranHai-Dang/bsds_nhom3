# 06. Đánh giá kết quả và mô hình

> Ví dụ đã điền: [06_MODEL_EVALUATION_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/06_MODEL_EVALUATION_TEMPLATE.md)

| Mục đích | Đánh giá hiệu năng, bất định và rủi ro lâm sàng. Phạm vi: đồng thuận phép đo, xét nghiệm chẩn đoán, hồi quy tuyến tính, logistic, sống còn; **không gồm học máy** |
|---|---|
| Chuẩn đầu ra | CLO4, CLO5 |
| Hạn | Nháp M3 (tuần 12); hoàn thiện M4 |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Hiệu năng

**Chỉ số phù hợp** (ví dụ độ chệch và giới hạn đồng thuận; Se, Sp, PPV, NPV, AUC; RMSE, R²; tỷ số nguy cơ)

Đánh giá bộ phân loại XGBoost (cửa sổ đỉnh 5 s, 177 đặc trưng Haar-L4 + SPP 4-2-1 sau lọc $\vert{}r\vert{} > 0.98$) trên hai nhánh:Nhị phân (Fall vs. ADL): Accuracy, F1_Fall, Macro-F1, Sensitivity_Fall (độ nhạy phát hiện ngã) và ma trận nhầm lẫn.Đa nhóm (group_map): Macro-F1, Macro-Sensitivity cùng F1 và Sensitivity từng nhóm (đặc biệt chú ý các nhóm ít mẫu như BHF, LHF).So sánh rút gọn đặc trưng (210 vs. 177): Đối chiếu F1 theo từng đối tượng bằng kiểm định Wilcoxon signed-rank.

**Bất định** (khoảng tin cậy 95% cho mỗi chỉ số, cách tính)

Khoảng tin cậy 95% tính bằng subject-level bootstrap (1.000 lần lặp, lấy mẫu có hoàn lại theo subject_id để giữ cấu trúc cụm đối tượng):

Áp dụng trên OOF của 5-fold StratifiedGroupKFold (CV & ablation), tập Test cố định (hold-out) và OOF của LeaveOneGroupOut (LOSO).

**Chẩn đoán giả định** (đồ thị, kiểm tra và kết luận)

Chống rò rỉ tiền xử lý: keep_mask xác định từ Train; ColumnTransformer (StandardScaler, RobustScaler, log1p + RobustScaler) fit trong từng fold (CV/ablation/LOSO) hoặc chỉ trên Train (hold-out).

Cân bằng lớp: SMOTE dùng trong fold (CV/ablation) hoặc trên Train (hold-out) cho đồng nhất pipeline; riêng LOSO giữ compute_sample_weight("balanced") không SMOTE để tránh nội suy chéo giữa đối tượng lạ.

Kiểm tra phân phối & tương quan: Đối chiếu ma trận nhầm lẫn và phân tích lỗi theo từng đối tượng (n_fn, n_fp) thay vì chỉ nhìn điểm gộp.

## Rủi ro

**Hiệu chuẩn** (với mô hình dự báo xác suất; nếu không có, ghi Không áp dụng và lý do)

Chưa báo cáo đường cong hiệu chuẩn (reliability diagram / Brier score / ECE) cho xác suất đầu ra của XGBoost sau SMOTE hoặc sample_weight; vì vậy chưa coi xác suất dự báo là hiệu chuẩn tốt cho phân tầng nguy cơ trực tiếp

**Hệ quả của sai lầm** (âm tính giả, dương tính giả hoặc sai số đo trong bối cảnh lâm sàng)

Âm tính giả (FN, bỏ sót Fall): Trễ hoặc không kích hoạt cảnh báo khi té ngã, nguy cơ cao ở người cao tuổi hoặc nhóm ngã ít mẫu (BHF, LHF).

Dương tính giả (FP, báo nhầm ADL thành Fall): Gây báo động giả liên tục, giảm tin cậy vào hệ thống và làm hao hụt nguồn lực hỗ trợ.

Sai số đo/phân nhóm: Nhầm lẫn giữa các phân nhóm ngã/hoạt động làm giảm giá trị chẩn đoán thứ cấp trong theo dõi phục hồi.

**Giới hạn** (phạm vi không được suy rộng)

Lệch phân bố lớp (15.97x ở group_map, 2.80x ở nhị phân): Các nhóm ít mẫu (BHF, LHF: 90 mẫu) dễ chịu ảnh hưởng của SMOTE ở train/hold-out; LOSO giữ trọng số cân bằng để tránh nội suy chéo.

Biến thiên giữa đối tượng ở LOSO: Dáng đi, biên độ va chạm và số ca ngã khác nhau giữa từng người làm điểm OOF gộp không phản ánh hết các ca biên (n_fn, n_fp).

Phạm vi cảm biến đeo thắt lưng: Chưa kiểm chứng cho vị trí đeo khác (cổ tay, túi quần/áo), môi trường tự do ngoài đời thực

## Tiêu chí đạt

- Mọi chỉ số chính có khoảng tin cậy hoặc nêu lý do không có.

## Lỗi thường gặp

- Chỉ báo p-value.
- Đánh giá mô hình trên chính dữ liệu khớp mà không nói rõ.
