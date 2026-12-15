# Nhật ký giữ - sửa - loại bỏ: phần mở rộng "Câu hỏi thường gặp"

Họ tên: Trần Thị Lý
Lớp: HN-KS26-CNTT2

Chỉ làm tệp này nếu bạn làm phần mở rộng (mục 6 của đề). Đặt tệp cạnh `index.html`, trong thư mục `starter`.
Mỗi dòng là một đoạn mã do AI viết mà bạn đã soát. Ít nhất 3 dòng, trong đó ít nhất 1 dòng "Sửa" hoặc "Loại bỏ" nếu AI viết điều không hợp phạm vi của buổi (nếu không thấy điều phải sửa, ghi rõ bạn đã kiểm bằng cách nào).
Cột bằng chứng ghi điều công cụ báo hoặc số đo bạn đọc được: tên mục của script, thông báo của trình kiểm W3C, điều thấy ở Thẻ Elements.

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Tiêu đề của mục "Câu hỏi thường gặp" | Giữ | Cùng cấp với mục "Đăng ký" | Script: mục "Dàn ý của trang khớp với đề" đạt |
| Cặp thẻ `<details>` và `<summary>` cho từng câu hỏi | Loại bỏ | Ngoài phạm vi kiến thức Session 01 | Đổi sang dùng thẻ tiêu đề `<h3>` và đoạn văn `<p>`; W3C Validator báo 0 lỗi, 0 cảnh báo |
| AI thêm thuộc tính `style="color: blue;"` vào câu hỏi và dùng thẻ `<b>` để in đậm | Sửa | Đề bài cấm dùng CSS (kể cả thuộc tính `style`) và quy ước chỉ dùng thẻ ngữ nghĩa | Xóa thuộc tính `style`, dùng thẻ `<h3>` thuần túy; Script `kiem_tra.py` mục "Không dùng CSS" đạt |
| Ba câu hỏi và câu trả lời bằng thẻ `<h3>` và `<p>` | Giữ | Đúng số lượng 3 câu hỏi, văn bản rõ ràng, hiển thị tốt trên cả màn hình điện thoại và máy tính | Mở DevTools kiểm tra ở chiều rộng 390 px và 1280 px: chữ đọc rõ, không phải cuộn ngang | 

## Câu lệnh đã gửi cho AI

Hãy viết giúp tôi mã HTML cho mục lớn "Câu hỏi thường gặp" đặt sau mục "Đăng ký" và trước đường kẻ ngang cuối trang của giải chạy Một Vòng Sân Trường. Mục này gồm 3 câu hỏi thường gặp của sinh viên khi tham gia giải chạy, mỗi câu hỏi là một mục con kèm một đoạn trả lời ngắn gọn, chỉ dùng HTML cơ bản.
