# Tồn Kho Shop 📦

Quản lý tồn kho đơn giản cho shop nhỏ Việt Nam. Một file `index.html` duy nhất, chạy hoàn toàn trên trình duyệt.

## Tính năng
- Thêm/xóa sản phẩm, mã SKU, số lượng, giá bán
- Nút +/− điều chỉnh tồn kho nhanh
- Cảnh báo **sắp hết hàng** (ngưỡng tự đặt) và **hết hàng**
- Thống kê: số sản phẩm, tổng tồn, giá trị tồn kho
- Tìm kiếm theo tên/SKU
- Xuất CSV (mở bằng Excel) và nhập CSV
- Dữ liệu lưu bằng `localStorage` trên máy người dùng — không gửi đi đâu

## Định dạng CSV
```csv
ten,sku,so_luong,gia
Áo thun basic,AT-001,24,149000
```

## Nguồn cảm hứng & giấy phép tham khảo
Ý tưởng quản lý kho cho doanh nghiệp nhỏ, cảnh báo tồn thấp và xuất CSV được lấy cảm hứng từ các dự án mã nguồn mở như [omahs/invenio](https://github.com/omahs/invenio) (MIT) và [jaysenNaidoo/InvenTrack](https://github.com/jaysenNaidoo/InvenTrack) (MIT).

**Mã nguồn trong repo này là nguyên bản, tự viết từ đầu, không sao chép mã từ các dự án trên.** Chỉ học ý tưởng tính năng. Nếu sau này tái sử dụng mã của bên thứ ba, sẽ ghi nguồn và tuân thủ giấy phép tương ứng.

## Giấy phép
MIT — dùng tự do, ghi nguồn là vui rồi.
