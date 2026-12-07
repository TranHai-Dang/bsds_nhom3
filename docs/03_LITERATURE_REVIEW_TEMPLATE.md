# 03. Tổng quan y văn

> Ví dụ đã điền: [03_LITERATURE_REVIEW_TEMPLATE.md](https://github.com/fossbk-spec/bsds-project-template/blob/example/docs/03_LITERATURE_REVIEW_TEMPLATE.md)

| Mục đích | Tổng hợp bằng chứng với trích dẫn đã kiểm chứng |
|---|---|
| Chuẩn đầu ra | CLO1, CLO7 |
| Hạn | M2 (tuần 8) |

Thay mỗi `[ĐIỀN ...]` bằng nội dung. Mục không áp dụng ghi `Không áp dụng — <lý do>`.

## Tìm kiếm

**Chiến lược tìm kiếm** (từ khoá, toán tử Boolean, cơ sở dữ liệu, ngày tìm)

- Cơ sở dữ liệu: IEEE Xplore, PubMed, ScienceDirect (Elsevier), MDPI Sensors và Google Scholar.
- Từ khóa: ("fall detection") AND ("SisFall" OR "UR Fall")`
- Tiêu chí lọc:= Các nghiên cứu liên quan đến phát hiện té ngã có sử dụng hoặc đối chiếu trên bộ dữ liệu `SisFall`, ưu tiên bài báo toàn văn có phương pháp luận và chỉ số đánh giá rõ ràng.(lọc dựa trên các nghiên cứu từ 2021-2026, trừ bài gốc của bộ dữ liệu (2017) thêm vào làm đối chứng)
- Ngày tìm kiếm thực hiện: Cập nhật lần cuối ngày 02/12/2026.

**Công cụ AI đã dùng** (công cụ, mục đích; ghi vào prompts/)

Gemini Notebok: Dùng để gợi ý mở rộng cụm từ khóa tìm kiếm sau khi đọc được 1 vài bài và tìm được bộ dữ liệu, tóm tắt cấu trúc phương pháp luận của các bài báo đã tải toàn văn (PDF), rà soát thuật ngữ thống kê/xử lý tín hiệu và định dạng bảng tổng hợp. Toàn bộ prompt sử dụng được ghi tại thư mục `prompts/PROMPT_LOG.md`.

**Cách kiểm chứng trích dẫn** (đối chiếu thủ công tác giả, năm, DOI, số liệu gốc)

Tải toàn bộ pdf của các bài được chọn, đối chiếu các thông tin tên tác giả, năm, DOI, kết quả của từng bài thông qua đọc và so sánh với bảng trích dẫn được tổng hợp

## Bằng chứng

**Ma trận bằng chứng** (bảng: Tác giả/Năm, Thiết kế, Cỡ mẫu, Phương pháp, Kết quả chính, Hạn chế, DOI)

[ĐIỀN M2: ma trận bằng chứng]

**Khoảng trống** (điều y văn chưa trả lời)

[ĐIỀN M2: khoảng trống]

## Tiêu chí đạt

- 100% trích dẫn đã mở nguồn gốc để kiểm tra.
- Có DOI khi tài liệu có DOI.

## Lỗi thường gặp

- Chép trích dẫn do AI sinh ra.
- Trích số liệu từ tóm tắt mà không đọc bài.
