# Merry Christmas

Cây thông Noel trang trí rực rỡ giữa biển mây, dựng 3D thật bằng three.js. Cuộn để đi từ sương sớm, qua nắng chiều, tới lúc cây lên đèn.

Toàn bộ trang là một file `index.html`, không có bước build. three.js 0.187.0 và phông chữ nạp từ CDN nên cần mạng.

## Chạy tại máy

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

Mở http://127.0.0.1:8080.

## Đưa lên Vercel

Nối repo vào Vercel, chọn Framework Preset là **Other**, để trống Build Command và Output Directory.

## Làm hình nền Mac

Thêm `?nen` vào cuối link rồi đưa vào [Plash](https://sindresorhus.com/plash). Trang tự đổi ánh sáng theo giờ máy, không cần cuộn: bình minh khoảng 5:18–7:00, cây lên đèn 17:06–18:00, sáng suốt đêm.

Từ 18:05 đến 23:30, cứ khoảng 3 phút ông già Noel và đàn tuần lộc bay ngang, lượn quanh cây một vòng. Bản siêu nhẹ không có đoàn xe và tuyết.

- `?nen&nhe`: siêu nhẹ, khoảng 10 khung/giây, không hào quang; dùng khi chạy pin, hai màn hình, hoặc máy nóng
- `?nen&gio=17.5`: xem đúng một giờ (17:30)
- `?nen&gio=20&xe=24`: xem ngay ông già Noel (đứng yên ở giây 24 của chuyến bay)
- `?nen&nhanh`: trọn một ngày trong 60 giây
