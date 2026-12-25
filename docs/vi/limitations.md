# Giới hạn của Color Picker: Photo & RAL

Do nhà phát triển (lapnito.cz s.r.o.) duy trì. Đã đối chiếu với các cửa hàng ứng dụng ngày 2026-11-27.

Color Picker: Photo & RAL đọc màu qua camera điện thoại, nên kết quả đọc phụ thuộc vào camera và ánh sáng. Trang này liệt kê những gì nguồn cho biết ứng dụng không làm hoặc không thể đảm bảo.

## Đọc màu bằng camera chính xác đến mức nào?

Kết quả đọc bằng camera trong Color Picker: Photo & RAL phụ thuộc vào cảm biến camera và điều kiện ánh sáng. README của kho mã nói rõ điều này và khuyên dùng ánh sáng tốt, trung tính và giữ tay vững. Trang cửa hàng mô tả lấy mẫu theo vùng, hiệu chỉnh cân bằng trắng và thước đo độ tin cậy là công cụ hỗ trợ khi ánh sáng khó. Nguồn không khẳng định độ chính xác ngang với một thiết bị đo chuyên dụng.

## Kết quả khớp RAL có phải là đúng màu sơn đó không?

Không. Color Picker: Photo & RAL tìm mục gần nhất trong bảng màu theo Delta E (CIEDE2000). Kết quả là màu trong bảng gần nhất với màu camera đọc được. Nguồn không khẳng định màu sơn được khớp sẽ trông giống hệt bề mặt ban đầu.

## Có sẵn những bảng màu sơn nào?

Chỉ RAL Classic được nêu là có sẵn. Các bảng màu khác người dùng phải tự nhập. Nguồn không nêu tên bảng màu đi kèm nào khác.

## Mô phỏng mù màu có phải là bài kiểm tra thị lực không?

Không. Trang cửa hàng mô tả tính năng mô phỏng là xem trước bảng màu ở chế độ protanopia, deuteranopia, tritanopia và thang xám. Tính năng này không được mô tả là bài kiểm tra thị giác màu của một người.

## Ứng dụng có đồng bộ giữa các thiết bị không?

Lựa chọn đồng bộ duy nhất trang cửa hàng nêu ra là đồng bộ Google Drive tùy chọn. Bản sao lưu được mô tả là được mã hóa và lưu trên thiết bị. Nguồn không mô tả dịch vụ đám mây nào khác.

## Trang cửa hàng không ghi những gì?

- Phiên bản Android tối thiểu và dung lượng: không ghi trong dữ liệu trang công khai dùng ở đây
- Dung lượng tải về
- Đồng bộ Google Drive có cần tài khoản hay không
- Số ngôn ngữ bên trong ứng dụng (chỉ biết số ngôn ngữ trang cửa hàng: 50 trên App Store, 49 trên Google Play)
- Toàn bộ nội dung "có gì mới" của phiên bản 2.0 (dữ liệu cửa hàng chỉ có phần đầu)

## Khi nào nên dùng loại công cụ khác?

Khi một quyết định cần phép đo màu không phụ thuộc vào camera điện thoại hay ánh sáng trong phòng, ứng dụng camera bị giới hạn bởi cả hai yếu tố đó. Với màu đã có sẵn trong tệp kỹ thuật số trên máy tính, ống hút màu trong phần mềm thiết kế trên máy tính đọc giá trị trực tiếp từ tệp.

Xem [tính năng](features.md) để biết ứng dụng làm được gì.
