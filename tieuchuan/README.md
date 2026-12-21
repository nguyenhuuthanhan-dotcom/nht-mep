# Danh mục quy chuẩn – tiêu chuẩn cho NHT MEP

File `danhmuc.json` là danh mục mà phần mềm NHT MEP tải về khi bấm **Kiểm tra cập nhật** (mục Kiểm soát thiết kế → Tra cứu quy chuẩn – tiêu chuẩn).

- Mỗi lần sửa danh mục: tăng `ver` (số nguyên) và cập nhật `ngay`. Phần mềm chỉ nhận bản có `ver` lớn hơn bản đang có.
- `tinhTrang`: `hieu_luc` | `sap_hieu_luc` | `thay_the` | `het_hieu_luc` | `chua_kiem`.
- `kiem`: ngày đã đối chiếu với nguồn chính thức; để trống nghĩa là chưa đối chiếu (phần mềm tô vàng).
- Chỉ lưu danh mục. Không đưa toàn văn TCVN, IEC, ISO (có bản quyền) lên đây.
