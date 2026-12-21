# GameBook

Sổ tay quản trò: 34 trò chơi tiệc gồm ảo thuật thông đồng kiểu Ma thuật đen, đoán luật cả nhóm và đấu trí. Mở `index.html` trong trình duyệt, không cần cài đặt gì.

Mỗi trò có: chuẩn bị, cách chơi, luật bí mật (trò đấu trí thì là luật chi tiết), kịch bản mẫu, mẹo và biến thể. Đầu sổ có bảng tra nhanh.

Thêm trò mới: thêm một phần tử vào mảng `GAMES` trong `index.html`. Mục lục xếp trò theo con số đầu tiên trong `p` (ví dụ `3 người trở lên`); trò ảo thuật hai người (`g: 0`) mặc định vào mục 3 người. Muốn xếp khác thì thêm `min` từ 2 đến 5, ví dụ `min: 4` (5 nghĩa là từ 5 người trở lên).

## Đưa lên web (GitHub Pages)

Sau khi gộp vào `main`: vào **Settings → Pages**, ở mục *Build and deployment* chọn **Deploy from a branch**, nhánh `main`, thư mục `/ (root)`, bấm **Save**. Sau 1 đến 2 phút trang sẽ có ở `https://jaybatbai.github.io/GameBook/`.
