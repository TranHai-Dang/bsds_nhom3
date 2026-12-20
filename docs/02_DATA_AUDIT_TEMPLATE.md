# 02. Kiểm toán dữ liệu

> Ví dụ đã điền: [02_DATA_AUDIT_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/02_DATA_AUDIT_TEMPLATE.md)

| Mục đích | Đánh giá nguồn gốc, quyền sử dụng và chất lượng trước khi phân tích |
|---|---|
| Chuẩn đầu ra | CLO2 |
| Hạn | M2 (tuần 8) |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Danh mục và nguồn gốc

**Danh mục dữ liệu** (tệp, định dạng, dung lượng, số bản ghi, số biến)

`4.505` tệp định dạng `.txt` (`2.707` ADL, `1.798` Fall), `15,86` triệu mẫu (`200 Hz`, `22,03` giờ) từ `38` đối tượng (`SA01`–`SA23`, `SE01`–`SE15`), gồm `9` kênh cảm biến (giá trị thô đơn vị `bit`): `ADXL345` (`X`, `Y`, `Z` — gia tốc kế, 13-bit, dải đo 16g), `ITG3200` (`X`, `Y`, `Z` — con quay hồi chuyển, 16-bit, dải đo 2000 độ) và `MMA8451Q` (`X`, `Y`, `Z` — gia tốc kế, 14-bit, dải đo 8g).

**Nguồn gốc** (nơi thu thập, thời gian, cách lấy)

Thu thập bởi nhóm tác giả Angela Sucerquia, José David López và Jesús F. Vargas-Bonilla (công bố năm 2017 trên tạp chí Sensors) bằng thiết bị đeo gắn cố định tại vùng thắt lưng của 38 tình nguyện viên

**Giấy phép và quyền phân phối lại** (giấy phép, DUA; khai cả trong data/manifest.yml)

Bộ dữ liệu công bố kèm bài báo Sensors 2017 (10.3390/s17010198) theo giấy phép mở Creative Commons Attribution (CC BY 4.0), cho phép sử dụng, phân tích và phân phối lại phục vụ nghiên cứu/học thuật khi trích dẫn đầy đủ nguồn gốc tác giả và bài báo gốc

**Tình trạng ẩn danh** (đã loại định danh nào, ai xác nhận)

Dữ liệu gốc SisFall đã mã hóa ẩn danh theo mã đối tượng (SA01–SA23, SE01–SE15) và không chứa thông tin định danh cá nhân trực tiếp như họ tên, địa chỉ hay CCCD/mã số định danh.

## FAIR

**Findable** (định danh, DOI, mô tả)

Bộ dữ liệu gốc SisFall có định danh học thuật công bố (bài báo Sensors 2017, DOI gốc 10.3390/s17010198)

**Accessible** (cách truy cập, điều kiện)

Truy cập qua kho mã nguồn của nhóm

**Interoperable** (định dạng mở, đơn vị, từ điển biến)

Dữ liệu thô lưu dưới dạng văn bản thuần .txt phân tách bằng dấu phẩy (kèm ký tự ; cuối dòng) gồm 9 cột theo thứ tự ADXL345 (X, Y, Z), ITG3200 (X, Y, Z), MMA8451Q (X, Y, Z) ở tần số 200 Hz

**Reusable** (siêu dữ liệu, điều kiện tái sử dụng)

Kèm siêu dữ liệu mô tả đối tượng (SA/SE, tuổi, giới tính, cân nặng, chiều cao từ tệp thông tin của SisFall), mã kịch bản (D01–D19, F01–F15)

## Chất lượng

**Dữ liệu thiếu** (tỷ lệ theo biến, cơ chế MCAR, MAR, MNAR và căn cứ)

Tỷ lệ giá trị thiếu (NaN/Inf) trên mẫu hợp lệ của 9 kênh cảm biến là 0% (0 giá trị thiếu trên toàn bộ biến/kênh đã kiểm tra)
Không áp dụng — vì không có dữ liệu thiếu trên các tệp/mẫu hợp lệ sau bước kiểm tra tính toàn vẹn.

**Ngoại lai và lỗi thiết bị** (cách phát hiện và quyết định xử lý)

Lỗi bão hòa cảm biến (MMA8451Q 8g): Phát hiện qua kiểm tra biên độ cực trị (-8.000g / +7.999g) và thống kê độ nhọn (Kurtosis), thấy 24,4% tệp té ngã (438 / 1.798 tệp) bị cắt đỉnh va chạm làm méo xung và Jerk. Quyết định loại bỏ 3 kênh MMA8451Q, giữ 6 kênh (ADXL345 16g và ITG3200 2000 ∘/s).

**Nhật ký làm sạch** (mỗi quy tắc, số bản ghi bị ảnh hưởng)

Kiểm tra toàn vẹn và làm sạch cơ bản: Xử lý trên 4.505 tệp hợp lệ (0 giá trị thiếu trên 9 kênh gốc); áp dụng nan_to_num ở bước nạp ma trận để phòng lỗi số học.

Loại kênh bão hòa: Bỏ 3 kênh MMA8451Q (bão hòa ở 438 / 1.798 tệp Fall, 24,4%), giữ lại 6 kênh ADXL345 và ITG3200.

Loại bỏ kịch bản không sử dụng: Loại bỏ các tệp thuộc mã hoạt động D14, D17 và D19 khỏi tập dữ liệu phân tích

## Tiêu chí đạt

- Mọi quyết định làm sạch truy vết được tới mã.
- Từ điển dữ liệu khớp tên cột.

## Lỗi thường gặp

- Xoá ngoại lai không ghi lý do.
- Coi dữ liệu tải được là dữ liệu được phép phân phối lại.
