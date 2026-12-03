# Differentiating Falls From Daily Activity

Mẫu dự án học phần **Thống kê Y sinh và Khoa học Dữ liệu (BSDS)**.

> ### Mới bắt đầu? Đọc [QUICKSTART.md](QUICKSTART.md)
> Việc theo từng mốc: [M1](docs/milestones/M1.md) · [M2](docs/milestones/M2.md) · [M3](docs/milestones/M3.md) · [M4](docs/milestones/M4.md) | [Lỗi thường gặp](docs/FAQ.md) | [Dự án ví dụ](https://github.com/fossbk-spec/bsds-project-template/tree/example)
>
> Tạo repo nhóm bằng **Use this template**, chọn **Private**. **Không đưa dữ liệu bệnh nhân, thông tin cá nhân, dữ liệu có thoả thuận truy cập hoặc khoá bí mật lên GitHub.**
> Sau khi tạo repo nhóm, xoá khối này và thay tiêu đề.

## 1. Mục tiêu dự án
Phân biệt té ngã với sinh hoạt hằng ngày (ADL) từ tín hiệu IMU đeo thắt lưng chia độc lập theo đối tượng. Câu hỏi chính: tối ưu tần số lọc và cửa sổ trượt trên tập Train kèm đặc trưng đa miền và chuẩn hóa kháng lệch có nâng F1-Score trên tập Test độc lập so với đường cơ sở hay không?

## 2. Mô tả dữ liệu
Bộ dữ liệu SisFall ($200\text{ Hz}$, 38 đối tượng: 23 SA, 15 SE với SE06 có thử nghiệm ngã), 4.505 tệp hợp lệ (2.707 ADL, 1.798 Fall; ~15,86 triệu mẫu). Quy đổi đơn vị vật lý cho 9 kênh, loại 3 kênh MMA8451Q bão hòa ở 24,4% tệp ngã, giữ 6 kênh sạch và chia theo đối tượng (28 Train / 10 Test). Tuân thủ điều khoản học thuật SisFall, không phân phối lại trái phép dữ liệu thô.

## 3. Quy trình làm việc
Dữ liệu thô → `notebooks/01_cleaning` → `02_eda` → `03_inference` → `reports/`.

Làm sạch, loại kênh bão hòa và chia theo đối tượng trước khi cắt cửa sổ 2s , overlap 50%).Chọn tần số cắt (f_c) và cửa sổ trên tập Train bằng ANOVA F-Test + PSD; trích xuất 15 đặc trưng thời gian, Jerk, phổ (5–30 Hz) và góc nghiêng (0,5 Hz).Chạy RobustScaler + Yeo-Johnson, SelectKBest và SMOTE-Tomek trong Group 5-Fold CV theo F1-Score, rồi đánh giá một lần trên tập Test và phân tích lỗi (D11 vs. F11).

## 4. Cài đặt và thực thi
Cần Python 3.12 trở lên và Git (hoặc dùng GitHub Codespaces). Chạy được trên Windows, macOS, Linux.

```bash
python run.py setup       # cài đặt, chạy một lần
python run.py data        # lấy hoặc sinh dữ liệu
python run.py analysis    # chạy notebook theo thứ tự
python run.py check       # kiểm tra theo mốc trong project.yml; thêm M1..M4 để chọn mốc
python run.py report      # sinh báo cáo tiến độ
```

Kết quả mỗi mục kiểm tra là `ĐẠT`, `LỖI` hoặc `CHƯA KIỂM TRA`.

## 5. Giới hạn của nghiên cứu
[ĐIỀN M4: cỡ mẫu, sai lệch dữ liệu, phạm vi áp dụng]

---

## Lộ trình nộp

| Mốc | Tuần | Biểu mẫu và sản phẩm |
|---|---|---|
| M1 | 4 | `01` bản ý tưởng |
| M2 | 8 | `01`, `02`, `03`, `05`, kế hoạch `04`, sàng lọc đạo đức `07` phần A |
| M3 | 12 | Cập nhật `04`, `05`; nháp `06`; phát hành `v0.5.0` |
| M4 | 15 | `06`, `07` đầy đủ, `08`, khai báo AI, sổ tuyên bố; phát hành `v1.0.0` |

Trường cần điền có dạng `[ĐIỀN Mx: ...]`, trong đó `Mx` là mốc phải hoàn thành. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

Xem [CONTRIBUTING.md](CONTRIBUTING.md), [rubric](docs/RUBRIC.md) và [checklist nộp bài](docs/SUBMISSION_CHECKLIST.md).

## Chuyển dự án thành case study
Điền `reports/case_study/`, rồi chạy `python run.py export`. Script từ chối nếu thiếu: đồng ý công bố của mọi thành viên; dữ liệu được phép phân phối lại; `python run.py check M4` đạt toàn bộ; giảng viên duyệt. Dự án không bắt buộc trở thành case study.

Mã ghi hình và kết quả phải lấy đường dẫn từ `src/paths.py` (`FIGURES`, `REPORT`) để chạy được trong gói đã xuất.

## Giấy phép
Mã nguồn của mẫu: MIT (`LICENSE`). Biểu mẫu và tài liệu: CC BY 4.0 (`LICENSE-docs`). Chi tiết: [LICENSE_NOTES.md](LICENSE_NOTES.md).
