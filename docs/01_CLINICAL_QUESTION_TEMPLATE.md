# 01. Câu hỏi lâm sàng

> Ví dụ đã điền: [01_CLINICAL_QUESTION_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/01_CLINICAL_QUESTION_TEMPLATE.md)

| Mục đích | Chuyển vấn đề y sinh thành câu hỏi trả lời được |
|---|---|
| Chuẩn đầu ra | CLO1 |
| Hạn | Ý tưởng M1 (tuần 4); hoàn thiện M2 (tuần 8) |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Bối cảnh

**Bối cảnh** (thực trạng y tế hoặc kỹ thuật và khoảng trống tri thức)

Các hệ thống phát hiện té ngã dùng cảm biến quán tính (IMU) thường lọc thông thấp ở fc = 20 Hz, dễ giữ lại nhiễu xung từ sinh hoạt hằng ngày (ADL) gây báo động giả. Chưa rõ việc hạ tần số cắt xuống fc = 6 Hz kết hợp biến đổi Yeo-Johnson có giảm được báo động giả mà vẫn giữ vững độ nhạy so với mốc 20 Hz hay không.

**Các bên liên quan** (ai hưởng lợi hoặc chịu tác động)

Người cao tuổi có nguy cơ té ngã, nhân viên y tế, kỹ 

## Câu hỏi

**Quần thể** (đối tượng và tiêu chí chọn, loại)

Toàn bộ các chuỗi tín hiệu IMU 9 kênh hợp lệ (200 Hz, gắn thắt lưng) từ 38 người tham gia trong bộ dữ liệu chuẩn SisFall, gồm 19 hoạt động ADL và 15 kịch bản té ngã.

**Can thiệp hoặc phơi nhiễm** (PICO hoặc PECO; phép đo mới nếu là nghiên cứu đo lường)

Quy trình lọc thông thấp ở tần số cắt fc=6Hz, kết hợp tối ưu kích thước cửa sổ trượt, biến đổi Yeo-Johnson và huấn luyện các mô hình Học máy (Logistic Regression, Random Forest, LightGBM, XGBoost).

**So sánh** (nhóm hoặc phương pháp tham chiếu)

Quy trình đối chiếu sử dụng bộ lọc thông thấp tại ngưỡng tiêu chuẩn fc=20Hz (mô hình XGBoost_Baseline_20Hz) đánh giá trên cùng tập kiểm thử.  

**Kết cục** (biến đo, đơn vị, thời điểm)

Hiệu năng phân loại nhị phân (Té ngã vs. ADL) đánh giá tại mỗi cửa sổ trượt trên tập kiểm thử, đo bằng F1-score, Độ nhạy (Sensitivity), Độ đặc hiệu (Specificity) và AUROC/AUPRC

**Câu hỏi nghiên cứu** (một câu hỏi chính)

Trên bộ dữ liệu SisFall, việc áp dụng bộ lọc thông thấp tại fc = 6Hz kết hợp biến đổi Yeo-Johnson có cải thiện hoặc duy trì hiệu năng phát hiện té ngã (F1-score, độ nhạy, độ đặc hiệu) so với ngưỡng lọc đối chiếu fc = 20Hz hay không? 

## Giả thuyết và tác động

**Giả thuyết H0 và Ha** (nếu câu hỏi là ước lượng, nêu đại lượng cần ước lượng và ngưỡng chấp nhận)

Giả thuyết không (H0): Không có sự khác biệt có ý nghĩa thống kê về hiệu năng phân loại giữa fc = 6 Hzvà fc = 20  (Delta{Metric} = 0). 
Giả thuyết đối (Ha): Lọc ở fc = 6 Hz tạo ra sự khác biệt có ý nghĩa thống kê (Delta{Metric} \ 0), giảm báo động giả ở nhóm ADL trong khi vẫn duy trì độ nhạy đạt ngưỡng chấp nhận (Sensitivity >= 95).

**Tác động kỳ vọng** (kết quả giúp cải thiện điều gì, trong giới hạn nào)

Xác định ngưỡng lọc tối ưu fc = 6 giúp giảm cảnh báo giả và tiết kiệm tài nguyên tính toán khi triển khai mô hình lên thiết bị đeo nhúng.

## Tiêu chí đạt

- Câu hỏi có đủ quần thể, phép đo, so sánh, kết cục.
- Giả thuyết hoặc đại lượng ước lượng kiểm tra được.

## Lỗi thường gặp

- Câu hỏi quá rộng.
- Dùng ngôn ngữ nhân quả cho thiết kế quan sát.
