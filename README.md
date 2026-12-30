# Samae 3.7.1 — Bản dịch tiếng Việt

**Mở [Bang-dich.html](Bang-dich.html) để tra cứu tiếng Anh và tiếng Việt ngay trên máy, không cần kết nối mạng.** Nếu dùng Excel hoặc Numbers, hãy mở [Bang-dich.csv](Bang-dich.csv).

Đây là gói tài nguyên ngôn ngữ độc lập, không phải bản fork, ứng dụng cài đặt hay tệp IPA. Bản dịch chưa được tích hợp hoặc chạy thử trên iPhone.

| Thành phần | Số khóa trong gói | Tệp tiếng Việt |
| --- | ---: | --- |
| Ứng dụng | 2.523 / 3.548 (71,1%) | [App/vi.lproj/Localizable.strings](App/vi.lproj/Localizable.strings) |
| Tiện ích | 15 / 15 (100%) | [Widget/vi.lproj/Localizable.strings](Widget/vi.lproj/Localizable.strings) |

Gói gồm các mục điều hướng, cài đặt, hình nền, Samae Studio, chủ đề, biểu tượng, bàn phím, giao diện, ảnh, phông chữ, thẻ trong Ví và sao lưu. **1.025 khóa ứng dụng chưa có trong gói**, gồm các phần về khai thác hệ thống, vượt giới hạn truy cập, quản lý thiết bị và một số tùy chọn kỹ thuật. Các tệp này không bao gồm văn bản viết trực tiếp trong mã ứng dụng, hình chụp màn hình hoặc tài liệu của dự án.

## Cách tra cứu

- Gõ `hinh nen` để tìm **Hình nền**, hoặc `wallpaper` để tìm theo tiếng Anh. Không cần nhập dấu tiếng Việt hay phân biệt chữ hoa và chữ thường.
- Dùng `/` để chuyển đến ô tìm kiếm và `Esc` để xóa từ khóa. Nút hai mũi tên đổi vị trí hai cột.
- Chọn **Tiện ích** để xem riêng 15 mục của tiện ích. Bật **Chỉ hiện mục có biến** để đối chiếu các chuỗi như `Đã khôi phục %d tệp` hoặc `Xóa huy hiệu của ${app}`.
- Trong CSV, cột **Dòng gốc** là số dòng của tệp tiếng Anh tương ứng. Cột **Khóa** giữ nguyên mã tra cứu, có thể khác văn bản trong cột **Tiếng Anh**. Hai tệp `.strings` cùng tên nhưng thuộc hai thành phần khác nhau.

## Đối chiếu chất lượng

- Tệp tiếng Anh của ứng dụng có 3.569 dòng định nghĩa, tương ứng với 3.548 khóa riêng biệt. Không tính lặp 21 dòng trùng khóa. Số lượng ở bảng trên tính theo từng thành phần, không phải tỷ lệ màn hình đã dịch.
- Hai tệp `.strings` dùng UTF-8. Đã kiểm tra bằng `plutil` của Apple, đọc lại kết quả và đối chiếu từng khóa, giá trị, dấu cách đầu/cuối cùng các biến `%@`, `%d`, `%.2f`, `%1$d`, `%2$d` và `${app}`. Các mục chung giữa ứng dụng và tiện ích dùng cùng bản dịch.
- Một số tên riêng, tên sản phẩm, ký hiệu và đơn vị được giữ nguyên, ví dụ `Samae Studio`, `Liquid Glass`, `CarPlay`, `iPadOS` và `pt`.
- Tệp CSV dùng UTF-8 có BOM. Nếu Excel hiển thị sai dấu hoặc dồn dữ liệu vào một cột, chọn nhập từ văn bản/CSV, bảng mã UTF-8 và dấu phân cách là dấu phẩy.

## Nguồn và giấy phép

Bản dịch độc lập ngày 30/12/2026, dựa trên tài nguyên tiếng Anh của **Mikasa-san/Samae**, phiên bản 3.7.1, commit `449cdc8e0e51f3b8bd73791c460da8262cea19c4`:

- [Chuỗi giao diện ứng dụng](https://github.com/Mikasa-san/Samae/blob/449cdc8e0e51f3b8bd73791c460da8262cea19c4/Sources/Resources/en.lproj/Localizable.strings)
- [Chuỗi giao diện tiện ích](https://github.com/Mikasa-san/Samae/blob/449cdc8e0e51f3b8bd73791c460da8262cea19c4/Sources/Widgets/Resources/en.lproj/Localizable.strings)

Thuật ngữ tham khảo từ Apple Việt Nam: [Nút Tác vụ](https://support.apple.com/vi-vn/guide/iphone/iphe89d61d66/ios), [Điều khiển camera](https://support.apple.com/vi-vn/guide/iphone/iph0c397b154/ios), [Màn hình luôn bật](https://support.apple.com/vi-vn/guide/iphone/iph7117338a8/ios) và [Quản lý màn hình](https://support.apple.com/vi-vn/105075).

Gói này được cung cấp theo **GNU GPL v3**. Xem [LICENSE](LICENSE) để đọc nguyên văn giấy phép.
