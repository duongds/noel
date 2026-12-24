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

## Cài đặt

Bấm vào gốc cây (đống hộp quà, khoảnh tuyết quanh thân) để mở hộp cài đặt: chọn bài nhạc, âm lượng, dừng/bay đoàn xe, tuyết, ảnh trên cây, bóc quà. Đổi gì thì link đổi theo, nên bấm "Sao chép link" là gửi được đúng bản đang xem. Dùng bàn phím: nhấn Tab tới nút Cài đặt ở góc phải. `?tuyet=tat` để tắt tuyết ngay từ đầu.

Đang bật `?qua` thì bấm vào hộp quà là bóc quà; bấm vào khoảnh tuyết quanh hộp để mở cài đặt.

## Đoàn xe tuần lộc

- Bấm (hoặc chạm) vào đâu trên màn hình, ông già Noel bay qua đúng chỗ đó rồi bay tiếp tự do. Đốm sao vàng đánh dấu chỗ vừa bấm. Bấm sát mặt mây thì xe bay qua chỗ gần nhất phía trên.
- Phím cách: dừng xe, bấm lần nữa để bay tiếp. Lúc dừng, tuần lộc ngó quanh, cào chân, cúi đầu; ông già Noel ngoảnh lại vẫy tay nếu người xem không ở sau lưng ông.

Hai thao tác này không chạy ở bản siêu nhẹ, khi máy bật giảm chuyển động, hoặc khi máy không có GPU.

## Bóc quà

Mặc định ẩn. Thêm `?qua` vào link để bật: nút hộp quà hiện ở góc phải và bấm được vào các hộp dưới gốc cây. Ba lần đầu lần lượt ra 100.000 ₫, iPhone 18, iPad; từ lần thứ tư ngẫu nhiên một trong bốn món (thêm tour Sa Pa). Đếm theo phiên của tab: tải lại trang vẫn nhớ, đóng tab rồi mở lại thì đếm từ đầu. `?qua=lai` để bật và đếm lại từ đầu. Đổi món ở bảng `QUA` trong `index.html`. Đây chỉ là hiệu ứng, trang không trao quà thật.

Ảnh dùng trong quà (đã cắt cỡ), nằm ở `qua/`:

- `sapa-2.jpg`: [PhiLinhPhiLan](https://www.flickr.com/photos/61035477@N08/15377896956), [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/)
- `sapa-1.jpg`: [Nguyen Duc Loi](https://www.flickr.com/photos/85675121@N04/7862905458), CC BY 2.0
- `iphone.webp`, `hop-iphone.webp`: iPhone 18 Pro và hộp, [Olgierd Rudak](https://commons.wikimedia.org/wiki/File:Apple_iPhone_18_Pro_(2026-11-13)_2.jpg) ([hộp](https://commons.wikimedia.org/wiki/File:Apple_iPhone_18_Pro_box_(2026-11-12).jpg)), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), đã nắn thẳng và tách nền; bản sửa cũng theo CC BY-SA 4.0
- `ipad.webp`: iPad Pro M5, [茅野ふたば](https://commons.wikimedia.org/wiki/File:11-inch_iPad_Pro_M5_with_Apple_Pencil_Pro.jpg), CC BY-SA 4.0, đã nắn thẳng, tách nền, xoá dây chống trộm; bản sửa cũng theo CC BY-SA 4.0
- `li-xi.webp`: bao lì xì, [Biheo2812](https://commons.wikimedia.org/wiki/File:Bao_l%C3%AC_x%C3%AC1.jpg), CC0, đã nắn thẳng và tách nền
- `tien.jpg`: mặt sau tờ 100.000 đồng, nguồn Ngân hàng Nhà nước Việt Nam, lấy từ [Wikipedia tiếng Việt](https://vi.wikipedia.org/wiki/T%E1%BA%ADp_tin:100nghins.jpg) (Wikipedia xếp là hình không tự do). Giữ 408×184 điểm, tức 72 dpi ở cỡ thật, theo Nghị định 87/2023/NĐ-CP; đừng thay bằng bản nét hơn hay sửa hình.

## Ảnh trên cây

Mặc định tắt. Thêm `?anh` để treo ảnh lên cây; khi đó cảnh zoom cũng hướng vào cụm ảnh. Bấm vào ảnh để xem lớn: bấm hoặc lăn chuột để phóng, phím ← → hoặc vuốt để đổi ảnh, Esc để đóng.

Đổi ảnh: thay `anh/1.jpg` … `anh/8.jpg` và ô tương ứng trong `anh/treo.jpg` (tờ 4×2 ô). Vị trí và mô tả nằm ở bảng `ANH`.

## Nhạc nền

Mặc định bật, mỗi lần mở trang phát ngẫu nhiên một bài. Trình duyệt thường chặn tiếng tới lần bấm đầu tiên. Chọn bài bằng `?nhac=`: `jingle`, `demthanh`, `merry`, `joy`, `holy`, `deck`; `tat` để tắt. Hình nền `?nen` im lặng, trừ khi thêm `&nhac=`.

Thêm bài của bạn: thả `nhac/<tên>.mp3` (tên viết thường, không dấu) rồi mở `?nhac=<tên>`. Repo và trang công khai nên chỉ dùng bài bạn có quyền phát.

Sáu bản có sẵn do các ban nhạc Không quân Hoa Kỳ thu, thuộc phạm vi công cộng, lấy từ Wikimedia Commons.

Ghép nhiều tham số bằng `&`, ví dụ `?anh&nhac=demthanh`.
