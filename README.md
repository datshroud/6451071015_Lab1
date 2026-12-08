# LAB1 – Khai phá dữ liệu

## Cấu trúc
- `notebooks/`: 36 notebook, mỗi câu một file theo thứ tự template.
- `data/titanic.csv`: dữ liệu Titanic.\n- `data/tb_tracking.xlsx`: dữ liệu cảm biến do sinh viên bổ sung.\n- `data/groceries.csv`: 9.835 giao dịch, 169 mặt hàng do sinh viên bổ sung.
- `Bao_cao_LAB1_MSSV.docx`: bản báo cáo theo template, có gắn tên notebook cho từng câu.

## Trước khi chạy
1. Mở từng notebook bằng Jupyter Notebook/JupyterLab.
2. Sửa `STUDENT_NAME` và `STUDENT_ID` trong ô đầu tiên của từng notebook.
3. Đặt dữ liệu đúng tên:
   - `titanic.csv` đã có trong `data/`.
   - Bài báo VnExpress: đặt `vnexpress.html` hoặc `vnexpress.txt` cạnh notebook Bài 13–15.
   - Dữ liệu cảm biến: đặt `tb_tracking.xlsx` cạnh notebook Bài 16–18.
   - Online Retail và Groceries: notebook có mã tự tải dữ liệu từ nguồn công khai khi chạy.
4. Chạy notebook từ trên xuống dưới.
5. Chụp ảnh kết quả có hiển thị thanh taskbar Windows theo yêu cầu template và chèn vào báo cáo.

## Tên file
Tên hiện tại dùng tiền tố `MSSV_` vì chưa có MSSV. Khi biết MSSV, đổi tên các file `MSSV_LAB1_BaiN.ipynb` thành `<MSSV>_LAB1_BaiN.ipynb`; repository đặt tên `<MSSV>_Lab1`.

## Ánh xạ 36 notebook theo template
| Notebook | Phần trong template | Nội dung |
|---|---|---|
| 1–6 | Bài 2, trang 15–17 | Titanic |
| 7–12 | Bài 2, trang 28 | Bank Marketing (16 dòng mẫu trong tài liệu) |
| 13–18 | Bài 2, trang 30 | Văn bản VnExpress và cảm biến |
| 19–24 | Bài 2, trang 37–38 | Online Retail – United Kingdom |
| 25–30 | Bài 5a, trang 45 | Online Retail – Germany, min_sup 5%, min_conf 50% |
| 31–36 | Bài 6, trang 45 | Groceries – Apriori và FP-Growth |

## Lưu ý về dữ liệu
- Bài 2 trang 28: sử dụng đúng bảng minh họa 16 dòng trên trang 28–29, không thay thế bằng toàn bộ dữ liệu Bank Marketing.
- Bài 2 trang 30: file bài báo VnExpress vẫn chưa được tải lên; các notebook có kiểm tra file và báo lỗi rõ ràng thay vì sinh dữ liệu giả. File cảm biến và Groceries hiện đã được bổ sung.
- Online Retail: nguồn UCI Machine Learning Repository, DOI 10.24432/C5BW33.
- Groceries: dữ liệu 9.835 giao dịch, 169 mặt hàng như mô tả trong tài liệu; nguồn dữ liệu được liên kết trong notebook.
