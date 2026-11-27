# Kế hoạch quản lý dữ liệu (DMP) – PM2.5 Hà Nội 2019–2024
Tác giả: <Trần Văn Tài> · Phiên bản 1.0 · Ngày: <27-11-2026>

## 1. Mô tả dữ liệu
| Loại | Nguồn | Định dạng | Dung lượng ước tính | Vai trò |
|---|---|---|---|---|
| Dữ liệu thô PM2.5 (trung bình ngày từng cảm biến) | OpenAQ API v3 | CSV (chuyển từ JSON) | < 5 MB | Đầu vào, **bất biến** |
| Dữ liệu thô khí tượng | NASA POWER | CSV | < 1 MB | Đầu vào, **bất biến** |
| Dữ liệu đã xử lý | Tạo bởi notebook | CSV | < 1 MB | Dùng cho phân tích |
| Mã, nhật ký, kết quả, hình | Tác giả | .ipynb, .csv, .json, .png, .pdf | < 50 MB | Sản phẩm |

Dữ liệu thô không bị sửa tay. Mọi thay đổi chỉ thực hiện bằng mã và được ghi trong `processing_log.csv`.

## 2. Tài liệu hoá và siêu dữ liệu
- File `metadata.json` (cấu trúc gần DataCite) mô tả nguồn, biến, đơn vị, mã thiếu, phạm vi không-thời gian, giấy phép.
- Từ điển biến nằm trong metadata; nhật ký xử lý T0–T8; `README` ghi lệnh chạy.
- Tái lập: seed cố định, `environment.txt`, mã băm SHA-256 của dữ liệu thô trong `results.json`.
- Chuẩn: ngày ISO 8601, đơn vị SI/µg/m³, tên tham số theo nguồn gốc.

## 3. Đạo đức, bản quyền và giấy phép
- Dữ liệu là quan trắc môi trường, **không chứa dữ liệu cá nhân**.
- OpenAQ tổng hợp nhiều nhà cung cấp; giấy phép **khác nhau theo nguồn** → ghi lại cột `provider` và giấy phép tương ứng trước khi chia sẻ. Nếu giấy phép không cho tái phân phối, chỉ công bố mã, checksum và hướng dẫn tải lại.
- NASA POWER: trích dẫn nguồn theo điều khoản của dự án.
- Phần phái sinh và mã dự kiến: CC BY 4.0 / MIT, xác nhận tương thích với giấy phép nguồn.
- Trích dẫn đầy đủ: OpenAQ, NASA POWER, WHO 2021, QCVN 05:2023/BTNMT.

## 4. Lưu trữ, sao lưu, bảo mật
- Làm việc: Google Drive/Colab + kho Git riêng tư. Sao lưu: bản sao thứ hai trên ổ cá nhân mỗi khi hoàn thành mốc (quy tắc 3-2-1 ở mức tối thiểu).
- Khoá API OpenAQ chỉ lưu trong Colab Secrets/biến môi trường, **không** đưa vào notebook hay Git.
- Phiên bản hoá: Git tag `v1.0.0` cho bản nộp.

## 5. Chia sẻ và lưu giữ lâu dài
- Đăng bộ (mã + dữ liệu phái sinh nếu giấy phép cho phép + metadata + hình) lên **Zenodo** để có DOI (đáp ứng F1, R1.1); mã trên GitHub liên kết với Zenodo.
- Thời gian lưu giữ: ≥ 5 năm (theo chính sách Zenodo: dài hạn).
- Metadata để mở công khai ngay cả khi dữ liệu bị hạn chế.

## 6. Trách nhiệm và nguồn lực
| Việc | Người phụ trách | Hạn |
|---|---|---|
| Thu thập, làm sạch, phân tích | Tác giả | <ngày> |
| Rà soát giấy phép | Tác giả + giảng viên | <ngày> |
| Đăng Zenodo/GitHub | Tác giả | <ngày> |
Chi phí: 0 đồng (công cụ miễn phí).

## 7. Rủi ro và giảm thiểu
| Rủi ro | Giảm thiểu |
|---|---|
| API đổi cấu trúc/ngừng | Lưu đệm dữ liệu thô + checksum |
| Giấy phép hạn chế phân phối lại | Công bố mã + hướng dẫn tải |
| Mất dữ liệu | Sao lưu hai nơi + Zenodo |
| Lộ khoá API | Dùng Secrets, thu hồi khoá nếu lộ |
