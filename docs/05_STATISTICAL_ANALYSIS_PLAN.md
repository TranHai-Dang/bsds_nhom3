# 05. Kế hoạch phân tích thống kê (SAP)

> Ví dụ đã điền: [05_STATISTICAL_ANALYSIS_PLAN.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/05_STATISTICAL_ANALYSIS_PLAN.md)

| Mục đích | Định trước phân tích để tránh p-hacking |
|---|---|
| Chuẩn đầu ra | CLO3, CLO4, CLO5 |
| Hạn | M2 (tuần 8), **trước** phân tích chính thức; thay đổi ghi ở M3 |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Biến và phương pháp

**Biến kết cục** (tên cột, kiểu, đơn vị)

label (nhị phân rời rạc: 0 = ADL, 1 = Fall, không đơn vị); các chỉ số đánh giá chính trên từng cửa sổ trượt gồm F1-Score (%), Sensitivity (%), và FAR (tỷ lệ báo động giả, %).

**Biến giải thích và gây nhiễu** (lý do chọn)

Top-10 đặc trưng động học và phổ (`Max SVM`, `Max Jerk`, `Delta Tilt`, `FFT Energy`...) trích từ tín hiệu IMU đã lọc (`fc = 6 Hz`), để phản ánh xung va chạm và tư thế sau ngã. Biến gây nhiễu là `Subject ID` (đặc điểm vận động riêng từng người, kiểm soát bằng `GroupKFold`) và `Activity Code` (các ca biên như `D11`, `F11` dễ gây nhầm lẫn).

**Phương pháp chính** (kiểm định hoặc mô hình, cỡ hiệu ứng, khoảng tin cậy)

Kiểm định One-Way ANOVA F-test (f_classif, cỡ hiệu ứng là giá trị thống kê F) để sàng lọc đặc trưng; huấn luyện và so sánh các mô hình phân loại (Logistic Regression, Random Forest, XGBoost, LightGBM) 

**Giả định và cách kiểm tra** (độc lập, phân phối, phương sai, tỷ lệ nguy cơ)

Các cửa sổ cùng người tham gia không độc lập nên nhóm theo Subject ID (Group 5-Fold CV, tách Train/Test theo người); phân phối lệch và ngoại lai kiểm tra qua Skewness/Kurtosis và xử lý bằng RobustScaler + Yeo-Johnson; độ ổn định phương sai giữa các nhóm kiểm tra qua ± SD giữa các fold; tỷ lệ nguy cơ: Không áp dụng — bài toán phân loại nhị phân tĩnh theo cửa sổ thời gian, không phải phân tích sống còn.

## Cỡ mẫu và dự phòng

**Cỡ mẫu và lực kiểm định** (alpha, lực, cỡ hiệu ứng và nguồn; hoặc độ rộng khoảng tin cậy mục tiêu)

Bộ dữ liệu SisFall (38 đối tượng, 200 Hz) cho tập kiểm thử độc lập gồm 14.034 cửa sổ (12.684 ADL, 1.350 Fall). Dùng mức ý nghĩa alpha = 0.05 cho kiểm định ANOVA F-test lọc đặc trưng, mục tiêu duy trì độ lệch chuẩn giữa 5 fold nhỏ và độ rộng khoảng tin cậy 95% của F1-Score và Sensitivity hẹp (< 2%).

**Phân tích thay thế và độ nhạy** (phương án khi vi phạm giả định)

Nếu đặc trưng lệch/phi tuyến làm mô hình tuyến tính giảm hiệu năng: dùng Random Forest và XGBoost; khảo sát độ nhạy theo tần số cắt fc, kích thước cửa sổ × chồng lấp, số đặc trưng (k = 5 vs. k = 10)

**Đa so sánh** (cách kiểm soát)

Cố định trước tiêu chí đánh giá chính (`F1-Score`, `Sensitivity`, `FAR`) và quy trình `GroupKFold` (5-fold) trước khi so sánh các mô hình (`Logistic Regression`, `Random Forest`, `XGBoost`, `LightGBM`); ở bước lọc đặc trưng dùng xếp hạng Top-`k` (`SelectKBest(f_classif, k=10)`) theo giá trị thống kê $F$ thay vì chọn đơn lẻ theo $p$-value thô.

## Thay đổi so với kế hoạch

**Thay đổi và lý do** (ngày, nội dung, lý do; không sửa đè kế hoạch cũ)

Thay đổi phương pháp kiểm định thống kê (loại bỏ ANOVA, chuyển sang kiểm định phi tham số):Nội dung thay đổi: Loại bỏ hoàn toàn kiểm định ANOVA khỏi kế hoạch đánh giá (cả khi so sánh trước/sau tiền xử lý lẫn so sánh giữa các cấu hình cửa sổ/mô hình), thay thế bằng bộ kiểm định phi tham số gồm Kolmogorov–Smirnov (ks_2samp), Wilcoxon signed-rank (khi so sánh 2 điều kiện ghép cặp qua 5 fold GroupKFold) và Friedman test (khi so sánh đồng thời $\ge 3$ điều kiện qua 5 fold).Lý do:Hiểu sai về phạm vi và dạng suy biến của ANOVA: Ban đầu có sự nhầm lẫn khi dự kiến dùng ANOVA trong khi ANOVA vốn thiết kế cho so sánh phương sai từ $k \ge 3$ nhóm độc lập; còn khi áp dụng cho trường hợp $k = 2$ (như trước vs sau scale hoặc so sánh 2 nhánh scaler), one-way ANOVA thực chất suy biến thành two-sample t-test ($F = t^2$).Vi phạm các điều kiện áp dụng cốt lõi kể cả ở trường hợp $k = 2$: (i) Các phép đo qua 5 fold GroupKFold hoặc trước/sau biến đổi trên cùng tập dữ liệu là dữ liệu ghép cặp (paired/blocked) chứ không độc lập; (ii) số lượng fold nhỏ ($n = 5$) và phân phối đặc trưng cảm biến quán tính (SisFall) bị lệch mạnh, đuôi nặng nên không thỏa giả định phân phối chuẩn; (iii) phương sai trước và sau biến đổi không đồng nhất (vi phạm homoscedasticity), khiến thống kê $F$ (và $t$) bị sai lệch. Do đó, sử dụng kiểm định phi tham số (Wilcoxon, Friedman, KS) là bắt buộc để đảm bảo tính chính xác thống kê.

## Tiêu chí đạt

- Phương pháp khớp thiết kế và kiểu dữ liệu.
- Thay đổi sau M2 được ghi riêng.

## Lỗi thường gặp

- Chọn kiểm định sau khi xem p-value.
- Tính lực kiểm định hậu nghiệm từ chính kết quả.
