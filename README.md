# Merry Christmas

Cây thông Noel trang trí rực rỡ giữa biển mây, dựng 3D thật bằng three.js. Cuộn để đi từ sương sớm, qua nắng chiều, tới lúc cây lên đèn.

Trang là một file `index.html` cộng ảnh trong `anh/` và nhạc trong `nhac/`, không có bước build. three.js 0.187.0 và phông chữ nạp từ CDN nên cần mạng.

## Chạy tại máy

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

Mở http://127.0.0.1:8080.

## Đưa lên Vercel

Nối repo vào Vercel, chọn Framework Preset là **Other**, để trống Build Command và Output Directory.

## Làm hình nền Mac

Thêm `?nen` vào cuối link rồi đưa vào [Plash](https://sindresorhus.com/plash). Trang tự đổi ánh sáng theo giờ máy, không cần cuộn: bình minh khoảng 5:18–7:00, cây lên đèn 17:06–18:00, sáng suốt đêm.

Ông già Noel và đàn tuần lộc bay suốt cả ngày, mỗi lần mở trang một đường khác. Chuông vàng trên cây thỉnh thoảng tự rung, và rung mạnh khi xe bay ngang. Bản siêu nhẹ có chuông nhưng không có đoàn xe và tuyết.

- `?nen&nhe`: siêu nhẹ, khoảng 10 khung/giây, không hào quang; dùng khi chạy pin, hai màn hình, hoặc máy nóng
- `?nen&gio=17.5`: xem đúng một giờ (17:30)
- `?nen&nhanh`: trọn một ngày trong 60 giây
- `?xe=7`: cố định đường bay theo số đã chọn, để xem lại đúng một đường

## Ảnh trên cây

Bấm vào ảnh trên cây, hoặc nút ảnh ở góc phải, để xem ảnh lớn. Trong lúc xem: bấm vào ảnh hoặc lăn chuột để phóng to, kéo để dời, phím ← → hoặc vuốt để đổi ảnh, Esc để đóng. Trang phía sau không cuộn.

Đổi ảnh: thay `anh/1.jpg` … `anh/8.jpg` (ảnh lớn) và ô tương ứng trong `anh/treo.jpg` (tờ 4×2 ô, ô 1–4 hàng trên). Vị trí và mô tả nằm ở bảng `ANH` trong `index.html`.

## Nhạc nền

Nhạc bắt đầu sau lần bấm đầu tiên (trình duyệt không cho tự phát). Chọn bài bằng `?nhac=`:

| Tham số | Bài |
|---|---|
| `last` (mặc định trên máy tính; điện thoại mặc định `jingle` vì khung YouTube che cây) | Last Christmas – Wham! |
| `mariah` | All I Want for Christmas Is You – Mariah Carey |
| `santa` | Santa Tell Me – Ariana Grande |
| `snowman` | Snowman – Sia |
| `mistletoe` | Mistletoe – Justin Bieber |
| `underneath` | Underneath the Tree – Kelly Clarkson |
| `feliz` | Feliz Navidad – José Feliciano |
| `jolly` | Jolly Christmas – Bùi Công Nam |
| `muadong` | Mùa Đông Tình Yêu – Bùi Anh Tuấn, Hương Tràm |
| `hoanhip` | Hoà Nhịp Giáng Sinh – MIN |
| `muaha` | Đêm Giáng Sinh Mùa Hạ – buitruonglinh, BigDaddy… |
| `tuyetroi` | Tuyết Rơi Đêm Giáng Sinh – Thuỳ Chi |
| `jingle`, `demthanh`, `merry`, `joy` | Jingle Bells, Đêm Thánh Vô Cùng, We Wish You a Merry Christmas, Joy to the World (file trong `nhac/`) |
| `tat` | Tắt nhạc |

Mười hai bài đầu còn bản quyền nên phát qua khung YouTube nhỏ ở góc màn. Nhiều bài chỉ phát trên tên miền thật, mở bằng địa chỉ IP sẽ báo "video unavailable". Hình nền `?nen` im lặng, trừ khi thêm `&nhac=`.

Bốn bản trong `nhac/` do ban nhạc Không quân Hoa Kỳ thu, thuộc phạm vi công cộng, lấy từ Wikimedia Commons (Starlifter and Roots in Blue 2020; Silent Night của Singing Sergeants).
