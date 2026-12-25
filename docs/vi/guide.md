# Cách dùng Color Picker: Photo & RAL

Do nhà phát triển (lapnito.cz s.r.o.) duy trì. Đã đối chiếu với các cửa hàng ứng dụng ngày 2026-11-27.

## Cần chuẩn bị gì trước khi bắt đầu?

Bạn cần một điện thoại có camera và Color Picker: Photo & RAL cài từ App Store hoặc Google Play (xem [nơi tải](availability.md)). Không cần kết nối Internet. Trang cửa hàng mô tả ứng dụng là hoàn toàn ngoại tuyến. Để lấy màu từ camera hoặc thư viện ảnh, ứng dụng cần quyền truy cập camera và ảnh.

## Làm sao đọc màu bằng camera?

1. Mở chế độ lấy màu bằng camera trong Color Picker: Photo & RAL.
2. Hướng camera vào tường, vải hoặc đồ vật.
3. Đóng băng khung hình khi vùng bạn muốn đã hiện trên màn hình.
4. Khóa màu.
5. Xem thước đo độ tin cậy. Nếu ánh sáng khó, hãy hiệu chỉnh cân bằng trắng và đọc lại.

README của kho mã có thêm một lưu ý thực tế: dùng ánh sáng tốt, trung tính và cầm điện thoại thật chắc.

## Làm sao lấy màu từ ảnh?

1. Chọn một hình ảnh.
2. Để ứng dụng trích xuất các tông màu chủ đạo, hoặc tự đặt điểm lấy mẫu.
3. Chụm hai ngón tay để phóng to khi cần một điểm chính xác.

## Làm sao lấy mã màu?

Mở màu đã lưu. Color Picker: Photo & RAL hiển thị màu đó dưới dạng HEX, RGB, HSL, CMYK, LAB và OKLCH.

## Làm sao tìm màu sơn khớp?

1. Lấy màu từ tường hoặc từ ảnh.
2. So sánh với bảng màu RAL Classic có sẵn. Việc so sánh dùng Delta E (CIEDE2000).
3. Nếu hãng sơn của bạn dùng bảng màu khác, hãy nhập bảng màu đó và so sánh với nó.

## Làm sao kiểm tra khả năng tiếp cận của bảng màu?

1. Đưa các màu vào một bảng màu và gán vai trò cho chúng.
2. Chạy kiểm tra độ tương phản WCAG AA/AAA.
3. Xem trước bảng màu trong mô phỏng mù màu (protanopia, deuteranopia, tritanopia, thang xám).
4. Đọc báo cáo sức khỏe bảng màu để xem màu trùng, độ tương phản thấp và rủi ro về thị giác màu.

## Làm sao xuất màu vào dự án của tôi?

Chọn bảng màu và xuất theo định dạng mà công cụ của bạn đọc được: CSS, SCSS, Tailwind, Design Tokens JSON, SVG, PDF, GIMP GPL, Adobe ASE hoặc ACO, Apple CLR hoặc CSV.

## Làm sao giữ an toàn cho thư viện màu?

Tạo bản sao lưu được mã hóa trên thiết bị. Trước khi khôi phục, hãy dùng bản xem trước khôi phục. Đồng bộ Google Drive là tùy chọn.

## Làm sao lấy mã màu mà không cần ứng dụng?

Nếu màu đã nằm trong một hình ảnh kỹ thuật số trên máy tính, công cụ ống hút màu trong phần mềm thiết kế trên máy tính sẽ đọc được mã của nó. README mô tả Color Picker: Photo & RAL là công cụ cùng loại dành cho các bề mặt ngoài đời thực.
