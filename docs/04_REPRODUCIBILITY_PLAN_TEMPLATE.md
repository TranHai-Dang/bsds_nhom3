# 04. Kế hoạch tái lập

> Ví dụ đã điền: [04_REPRODUCIBILITY_PLAN_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/04_REPRODUCIBILITY_PLAN_TEMPLATE.md)

| Mục đích | Bảo đảm người khác chạy lại được từ dữ liệu thô |
|---|---|
| Chuẩn đầu ra | CLO6 |
| Hạn | Kế hoạch M2; cập nhật M3 |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Quản lý

**Quy ước nhánh và commit** (theo CONTRIBUTING hoặc quy ước riêng)

Theo CONTRIBUTING.md

**Môi trường** (phiên bản Python, tệp khoá phiên bản)

oogle Colab (Python 3.13.18 trên runtime Colab)

**Từ điển dữ liệu** (vị trí và người cập nhật; xem data/data_dictionary.csv)

`data/data_dictionary.csv`

## Thực thi

**Trình tự chạy** (lệnh và notebook theo thứ tự)

`1_SisFall_Cleaning.ipynb` -> `2_SisFall_EDA.ipynb` -> `3_SisFall_Preprocessing_Model.ipynb`

**Hạt giống ngẫu nhiên** (mặc định 42)

42

**Kết quả chạy lại trên máy sạch** (ai chạy, ngày, kết quả, khác biệt)

[ĐIỀN M3: kết quả chạy lại trên máy sạch]

## Tiêu chí đạt

- Một thành viên không viết mã chạy lại được.

## Lỗi thường gặp

- Sửa dữ liệu bằng tay ngoài mã.
- Đường dẫn tuyệt đối trên máy cá nhân.
