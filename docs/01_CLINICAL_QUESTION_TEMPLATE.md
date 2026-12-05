# 01. Câu hỏi lâm sàng

> Ví dụ đã điền: [01_CLINICAL_QUESTION_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/01_CLINICAL_QUESTION_TEMPLATE.md)

| Mục đích | Chuyển vấn đề y sinh thành câu hỏi trả lời được |
|---|---|
| Chuẩn đầu ra | CLO1 |
| Hạn | Ý tưởng M1 (tuần 4); hoàn thiện M2 (tuần 8) |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Bối cảnh

**Bối cảnh** (thực trạng y tế hoặc kỹ thuật và khoảng trống tri thức)

Té ngã gây chấn thương nặng và biến chứng ở người cao tuổi nếu không được phát hiện kịp thời. Các thiết bị đeo phát hiện té ngã thường dùng ngưỡng hoặc cách chọn thông số theo kinh nghiệm nên dễ báo động giả khi sinh hoạt hằng ngày hoặc bỏ sót té ngã nhẹ, đồng thời chưa được kiểm chứng chặt chẽ trên người mới chưa từng gặp trong dữ liệu. Chưa rõ cách xử lý tín hiệu và chọn thông số tối ưu hóa trên tập huấn luyện có cải thiện khả năng phân biệt té ngã với sinh hoạt thường ngày so với mốc thông thường hay không.

**Các bên liên quan** (ai hưởng lợi hoặc chịu tác động)

Người cao tuổi có nguy cơ té ngã, người chăm sóc và nhân viên y tế, cũng như kỹ sư phát triển hệ thống theo dõi chuyển động.

## Câu hỏi

**Quần thể** (đối tượng và tiêu chí chọn, loại)

Các bản ghi tín hiệu cảm biến quán tính đeo ở thắt lưng (200 Hz) từ 38 đối tượng trong bộ dữ liệu chuẩn SisFall (23 người trẻ SA, 15 người lớn tuổi SE với SE06 có thử nghiệm té ngã; gồm 19 kịch bản ADL và 15 kịch bản té ngã)

**Can thiệp hoặc phơi nhiễm** (PICO hoặc PECO; phép đo mới nếu là nghiên cứu đo lường)

Quy trình lọc thông thấp ở tần số cắt fc=6Hz, kết hợp tối ưu kích thước cửa sổ trượt, biến đổi Yeo-Johnson và huấn luyện các mô hình Học máy (Logistic Regression, Random Forest, LightGBM, XGBoost).

**So sánh** (nhóm hoặc phương pháp tham chiếu)

Quy trình đối chiếu sử dụng ngưỡng lọc thông thấp truyền thống f_c = 20 Hz (cùng chuẩn hóa Z-score thông thường / mô hình tham chiếu) đánh giá trên cùng tập kiểm định chéo theo nhóm (Group 5-Fold CV) và tập 10 đối tượng kiểm thử độc lập.

**Kết cục** (biến đo, đơn vị, thời điểm)

Hiệu năng phân loại nhị phân (Té ngã vs. ADL) đánh giá tại mỗi cửa sổ trượt trên tập kiểm thử, đo bằng F1-score, Độ nhạy (Sensitivity), Độ đặc hiệu (Specificity) và AUROC/AUPRC

**Câu hỏi nghiên cứu** (một câu hỏi chính)

Trên bộ dữ liệu SisFall, việc áp dụng bộ lọc thông thấp tại fc = 6Hz kết hợp biến đổi Yeo-Johnson có cải thiện hoặc duy trì hiệu năng phát hiện té ngã (F1-score, độ nhạy, độ đặc hiệu) so với ngưỡng lọc đối chiếu fc = 20Hz hay không? 

## Giả thuyết và tác động

**Giả thuyết H0 và Ha** (nếu câu hỏi là ước lượng, nêu đại lượng cần ước lượng và ngưỡng chấp nhận)

Giả thuyết không (H0): Không có sự khác biệt có ý nghĩa thống kê về hiệu năng phân loại giữa fc = 6 Hzvà fc = 20. 
Giả thuyết đối (Ha): Lọc ở fc = 6 Hz tạo ra sự khác biệt có ý nghĩa thống kê (Delta{Metric} \ 0), giảm báo động giả ở nhóm ADL trong khi vẫn duy trì độ nhạy đạt ngưỡng chấp nhận (Sensitivity >= 95).

**Tác động kỳ vọng** (kết quả giúp cải thiện điều gì, trong giới hạn nào)

Xác định ngưỡng lọc tối ưu fc = 6 giúp giảm cảnh báo giả và tiết kiệm tài nguyên tính toán khi triển khai mô hình.

## Tiêu chí đạt

- Câu hỏi có đủ quần thể, phép đo, so sánh, kết cục.
- Giả thuyết hoặc đại lượng ước lượng kiểm tra được.

## Lỗi thường gặp

- Câu hỏi quá rộng.
- Dùng ngôn ngữ nhân quả cho thiết kế quan sát.
