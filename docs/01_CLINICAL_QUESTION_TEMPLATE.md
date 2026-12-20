# 01. Câu hỏi lâm sàng

> Ví dụ đã điền: [01_CLINICAL_QUESTION_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/01_CLINICAL_QUESTION_TEMPLATE.md)

| Mục đích | Chuyển vấn đề y sinh thành câu hỏi trả lời được |
|---|---|
| Chuẩn đầu ra | CLO1 |
| Hạn | Ý tưởng M1 (tuần 4); hoàn thiện M2 (tuần 8) |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Bối cảnh

**Bối cảnh** (thực trạng y tế hoặc kỹ thuật và khoảng trống tri thức)

Té ngã gây chấn thương nặng và biến chứng ở người cao tuổi nếu không được phát hiện kịp thời. Các thiết bị đeo phát hiện té ngã thường dùng ngưỡng hoặc cách chọn thông số theo kinh nghiệm nên dễ báo động giả khi sinh hoạt hằng ngày hoặc bỏ sót té ngã nhẹ, đồng thời chưa được kiểm chứng chặt chẽ trên người mới chưa từng gặp trong dữ liệu. Chưa rõ việc kết hợp cửa sổ đỉnh 5 s, đặc trưng đa phân giải Haar-L4 + SPP 4-2-1, lọc đa cộng tuyến ($\vert{}r\vert{} > 0.98$, $210 \rightarrow 177$), chuẩn hóa theo manifest và XGBoost có duy trì độ ổn định trên tập kiểm thử độc lập và kiểm chứng xuyên đối tượng (LOSO) hay không.
**Các bên liên quan** (ai hưởng lợi hoặc chịu tác động)

Người cao tuổi có nguy cơ té ngã, người chăm sóc và nhân viên y tế, cũng như kỹ sư phát triển hệ thống theo dõi chuyển động.

## Câu hỏi

**Quần thể** (đối tượng và tiêu chí chọn, loại)

Các bản ghi tín hiệu cảm biến quán tính đeo ở thắt lưng ($200\text{ Hz}$) từ 38 đối tượng trong bộ dữ liệu chuẩn SisFall (23 người trẻ SA, 15 người lớn tuổi SE với SE06 có thử nghiệm té ngã; 6 kênh sạch ADXL345 + ITG3200 sau khi loại 3 kênh MMA8451Q bão hòa và loại các kịch bản D14, D17, D19).
**Can thiệp hoặc phơi nhiễm** (PICO hoặc PECO; phép đo mới nếu là nghiên cứu đo lường)

Quy trình cửa sổ đỉnh 5 s, trích xuất 210 đặc trưng Haar-L4 + SPP 4-2-1, lọc đa cộng tuyến giữ 177 đặc trưng ($\vert{}r\vert{} > 0.98$), chuẩn hóa theo manifest (StandardScaler, RobustScaler, log1p + RobustScaler), cân bằng lớp (SMOTE trong fold/train cho CV/ablation/hold-out; compute_sample_weight("balanced") cho LOSO) và phân loại bằng XGBoost (nhánh nhị phân Fall vs. ADL và đa nhóm group_map).

**So sánh** (nhóm hoặc phương pháp tham chiếu)

Đối chiếu nội bộ theo thiết kế ablation: bộ đặc trưng gốc 210 chiều so với bộ rút gọn 177 chiều (kiểm định Wilcoxon theo đối tượng), đối chiếu dải cửa sổ 2–6 s trên XGBoost, và so sánh tính tổng quát hóa giữa 5-fold StratifiedGroupKFold, tập hold-out cố định (28 Train / 10 Test theo đối tượng) và LeaveOneGroupOut (LOSO).

**Kết cục** (biến đo, đơn vị, thời điểm)

Hiệu năng trên cửa sổ 5 s (kèm khoảng tin cậy 95% bootstrap cấp đối tượng):

Nhị phân (Fall vs. ADL): Accuracy, F1_Fall, Macro-F1, Sensitivity_Fall và ma trận nhầm lẫn.

Đa nhóm (group_map): Macro-F1, Macro-Sensitivity, cùng F1 và Sensitivity từng nhóm (đặc biệt BHF, LHF).
**Câu hỏi nghiên cứu** (một câu hỏi chính)

Trên bộ dữ liệu SisFall (6 kênh sạch, loại D14/D17/D19), bộ phân loại XGBoost sử dụng cửa sổ đỉnh 5 s và 177 đặc trưng Haar-L4 + SPP 4-2-1 có đạt hiệu năng phân loại (Fall vs. ADL và group_map) tương đương hoặc tốt hơn bộ 210 đặc trưng và duy trì khả năng tổng quát hóa trên tập Test độc lập lẫn LOSO hay không?

## Giả thuyết và tác động

**Giả thuyết H0 và Ha** (nếu câu hỏi là ước lượng, nêu đại lượng cần ước lượng và ngưỡng chấp nhận)

Giả thuyết không (H0): Không có sự khác biệt có ý nghĩa thống kê về F1 theo đối tượng giữa bộ 210 đặc trưng và bộ 177 đặc trưng sau lọc $\vert{}r\vert{} > 0.98$ trên XGBoost.
Giả thuyết đối (Ha): Bộ 177 đặc trưng rút gọn duy trì được hiệu năng tương đương hoặc cao hơn (không suy giảm có ý nghĩa theo kiểm định Wilcoxon) trên CV/hold-out đồng thời giữ được độ nhạy phát hiện ngã cao ở mức chấp nhận theo bối cảnh đánh giá..

**Tác động kỳ vọng** (kết quả giúp cải thiện điều gì, trong giới hạn nào)

Giảm dư thừa đặc trưng ($210 \rightarrow 177$) và thống nhất một họ mô hình XGBoost giúp báo cáo dễ tái lập hơn, đồng thời chỉ rõ giới hạn về lệch phân bố lớp (15.97x ở group_map), biến thiên giữa đối tượng ở LOSO và phạm vi cảm biến đeo thắt lưng.

## Tiêu chí đạt

- Câu hỏi có đủ quần thể, phép đo, so sánh, kết cục.
- Giả thuyết hoặc đại lượng ước lượng kiểm tra được.

## Lỗi thường gặp

- Câu hỏi quá rộng.
- Dùng ngôn ngữ nhân quả cho thiết kế quan sát.
