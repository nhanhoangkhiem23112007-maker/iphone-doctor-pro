# iPhone Doctor Pro Full Diagnostic — v1.1

Bản nâng cấp trực tiếp từ bộ mã nguồn v1.0. PWA ưu tiên iPhone 13, hỗ trợ trình duyệt desktop/mobile, giao diện sáng/tối, lưu trữ và xử lý phiên chẩn đoán cục bộ.

## 12 mô-đun
1. Pin & sức khỏe pin — nhập Battery Health và Peak Performance Capability từ Cài đặt.
2. Nhiệt & tải nhiệt — đánh giá triệu chứng/ngữ cảnh; không giả lập số °C.
3. Apple Analytics — chọn tệp `.ips`, `.txt`, `.json` trên thiết bị, tìm một số trường pin phổ biến nếu có.
4. Hiệu năng — benchmark JavaScript tham khảo.
5. Bộ nhớ ứng dụng — Storage Estimate của vùng dữ liệu web.
6. Kết nối mạng — online/offline và thông tin connection nếu trình duyệt cung cấp.
7. Cảm ứng đa điểm — bài chạm 9 vùng.
8. Màn hình — bài kiểm tra màu toàn màn hình, người dùng tự quan sát.
9. Camera — mở camera qua quyền trình duyệt, không lưu ảnh.
10. Microphone — hiển thị biên độ âm thanh trực tiếp, không ghi âm.
11. Loa — phát âm báo thử và người dùng xác nhận kết quả.
12. Cảm biến & thao tác — DeviceMotion nếu được hỗ trợ/cấp quyền, checklist nút và Face ID do người dùng kiểm tra.

## Chạy PWA
1. Giải nén ZIP.
2. Đưa toàn bộ nội dung thư mục lên GitHub repository `iphone-doctor-pro`, nhánh `main`, thay thế các tệp cùng tên và thêm các tệp mới nếu có.
3. Trong GitHub, vào Settings → Pages. Chọn Deploy from a branch, branch `main`, folder `/ (root)`, rồi Save.
4. Chờ GitHub Pages triển khai xong, mở `https://nhanhoangkhiem23112007-maker.github.io/iphone-doctor-pro/` bằng Safari.
5. Chọn Chia sẻ → Thêm vào Màn hình chính. Nếu đã cài bản cũ, đóng PWA, mở lại Safari và tải mới; có thể cần xóa biểu tượng cũ rồi thêm lại để nhận manifest mới.

PWA và Service Worker cần HTTPS. Không chạy bằng cách mở trực tiếp `index.html` từ ứng dụng Tệp.

## Đọc Apple Analytics trên iPhone
Trên iPhone: Cài đặt → Quyền riêng tư & Bảo mật → Phân tích & Cải tiến → Dữ liệu phân tích. Mở một tệp phù hợp, dùng Chia sẻ/Lưu vào Tệp nếu cần, sau đó chọn tệp trong mô-đun Apple Analytics của PWA.

Parser v1.1 dò các tên trường phổ biến như `CycleCount`, `BatteryCycleCount`, `MaximumCapacityPercent`, `DesignCapacity`, `MaximumFCC`, `FullChargeCapacity`. Tệp Analytics thay đổi theo phiên bản iOS và loại log; các trường có thể không xuất hiện hoặc không mang ý nghĩa giống nhau giữa các thiết bị. Không tìm thấy trường không đồng nghĩa pin không có dữ liệu. Luôn đối chiếu Battery Health trong Cài đặt. Tệp được đọc trong bộ nhớ trình duyệt, không upload.

## Quyền riêng tư
- Không có backend, tài khoản, telemetry hoặc API gửi dữ liệu chẩn đoán.
- Không lưu nội dung Analytics vào localStorage/IndexedDB; chỉ giữ kết quả trong bộ nhớ phiên.
- Camera/microphone chỉ mở sau thao tác cấp quyền; có nút dừng và tự dừng khi rời trang.
- Báo cáo TXT được tạo ngay trên thiết bị.

## Giới hạn iOS quan trọng
Safari/PWA không có API công khai để đọc trực tiếp nhiệt độ pin/CPU theo °C, Battery Health hệ thống, số chu kỳ sạc, dung lượng trống toàn máy, lịch sử tiêu thụ pin toàn hệ thống, tình trạng Face ID hoặc chạy Apple Diagnostics. Không thể dùng JavaScript để khẳng định phần cứng tốt/xấu. Mô-đun hiển thị/mic/loa yêu cầu người dùng xác nhận.

## Native iOS
Thư mục `native-ios` giữ SwiftUI starter từ v1.0. Giai đoạn Native tiếp theo nên tạo project Xcode hoàn chỉnh, bổ sung `UIDevice` battery level/state và `ProcessInfo.thermalState` (mức thermal state, không phải nhiệt độ °C), quyền camera/mic, export PDF và kiểm thử trên thiết bị thật. Các giới hạn sandbox iOS vẫn áp dụng.

## Kiểm tra trước phát hành
- Mở PWA bằng HTTPS trên iPhone 13 và desktop.
- Thử theme sáng/tối, benchmark, storage, network, touch, display.
- Thử camera/mic bằng quyền Safari; kiểm tra nút Dừng và rời trang.
- Chọn tệp Analytics thật và đối chiếu từng trường với nội dung gốc.
- Tạo và xuất TXT; xác nhận không có dữ liệu nhạy cảm ngoài ý muốn.

Đây là công cụ hỗ trợ sàng lọc, không thay thế Apple Diagnostics hoặc kỹ thuật viên sửa chữa.
