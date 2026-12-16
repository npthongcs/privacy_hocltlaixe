# Chính sách quyền riêng tư

- **Ứng dụng:** Ôn Thi Lý Thuyết Bằng Lái
- **Nhà phát triển:** Thong Nguyen
- **Liên hệ:** npthongcs@gmail.com
- **Cập nhật lần cuối:** 16/12/2026

Cảm ơn bạn đã dùng Ôn Thi Lý Thuyết Bằng Lái. Ứng dụng được làm để bạn ôn thi lý thuyết lái xe, không cần tài khoản và không thu thập thông tin cá nhân của bạn. Văn bản này giải thích ngắn gọn ứng dụng xử lý dữ liệu như thế nào.

## 1. Tóm tắt

- Không cần đăng ký, không đăng nhập.
- Không quảng cáo và không theo dõi bạn để quảng cáo.
- Tiến độ học chỉ lưu trên thiết bị của bạn. Chúng tôi không nhận được bản sao nào.
- Ứng dụng có thu thập **số liệu sử dụng ẩn danh và báo cáo lỗi** qua Firebase (Google) để cải thiện tính năng. Bạn tắt được bất cứ lúc nào trong Cài đặt.
- Ứng dụng không bán dữ liệu và không dùng dữ liệu cho mục đích thương mại.

## 2. Dữ liệu lưu trên thiết bị của bạn

Để ứng dụng hoạt động, các thông tin sau được lưu **ngay trên thiết bị** và không được gửi đi đâu:

- Hạng bằng bạn chọn.
- Kết quả từng câu hỏi bạn đã làm, các câu bạn đánh dấu, vị trí học dở.
- Lịch sử các bài thi thử và điểm số.
- Mục tiêu học mỗi ngày, ngày thi bạn tự đặt, nhật ký các ngày đã học và chuỗi ngày học.
- Cài đặt giao diện và giờ nhắc học.

Widget "Ôn nhanh" đọc một phần dữ liệu học (ví dụ câu hỏi cần hiển thị) qua vùng lưu trữ dùng chung giữa ứng dụng và widget trên cùng thiết bị. Dữ liệu này cũng không rời khỏi thiết bị.

Các thông tin trên không đến được với chúng tôi (ngoài phần số liệu ẩn danh nêu ở mục 3), nên chúng tôi không thể xem, khôi phục hay chuyển chúng sang thiết bị khác.

## 3. Số liệu sử dụng ẩn danh và báo cáo lỗi

Để biết ứng dụng có hoạt động ổn không và tính năng nào cần cải thiện, ứng dụng dùng **Firebase Analytics** và **Firebase Crashlytics** của Google. Dữ liệu được gửi gồm:

- **Báo cáo lỗi:** thông tin kỹ thuật khi ứng dụng bị đóng đột ngột (loại thiết bị, phiên bản iOS, phiên bản ứng dụng, chuỗi hàm gây lỗi).
- **Sự kiện sử dụng chung:** mở ứng dụng (trực tiếp, từ thông báo nhắc học hay từ widget), các bước làm quen khi mở app lần đầu (chọn hạng, xem từng trang giới thiệu, bỏ qua hay hoàn tất), bấm "Học tiếp", mở các mục Điểm liệt, Hay sai, Đã lưu, mở một chương, chuyển giữa các tab, bắt đầu, thoát giữa chừng (số câu đã làm trên tổng số câu) và hoàn thành bài thi thử (đạt hay không, số câu đúng), mở màn Phân tích, bấm ôn chương yếu, đạt mục tiêu ngày, bật hoặc tắt nhắc học, thêm widget lên màn hình, bấm gửi phản hồi, đánh giá hoặc chia sẻ ứng dụng.
- **Mã định danh ẩn danh** do Firebase tạo ra cho mỗi lần cài đặt ứng dụng, dùng để đếm số người dùng. Mã này không gắn với tên, email hay tài khoản của bạn.

Chúng tôi **không** gửi nội dung câu hỏi, đáp án bạn chọn, kết quả từng câu, tiến độ chi tiết hay bất kỳ thông tin nhận dạng cá nhân nào. Ứng dụng không dùng mã quảng cáo (IDFA) và không theo dõi bạn qua các ứng dụng hay trang web khác.

Mục đích duy nhất là cải thiện chất lượng và tính năng của ứng dụng. Dữ liệu không được bán, không dùng cho quảng cáo và không dùng cho mục đích thương mại. Google xử lý dữ liệu này theo các điều khoản của Firebase (https://firebase.google.com/support/privacy).

**Cách tắt:** vào **Cài đặt, Giới thiệu, Dữ liệu và số liệu ẩn danh** rồi gạt tắt. Khi tắt, ứng dụng không gửi số liệu và báo cáo lỗi nữa.

## 3b. Kết nối mạng để tải nội dung

Ứng dụng hoạt động đầy đủ khi không có mạng. Khi có mạng, ứng dụng có thể tải các tệp nội dung công khai (lời giải thích, thông báo cấu hình, bản sửa lỗi câu hỏi) từ kho lưu trữ công khai do nhà phát triển quản lý trên GitLab. Các yêu cầu này:

- chỉ **tải về** nội dung, không gửi dữ liệu học hay thông tin cá nhân của bạn;
- như mọi kết nối internet, máy chủ lưu trữ có thể thấy địa chỉ IP và thông tin kỹ thuật cơ bản của yêu cầu (loại thiết bị, thời điểm). Chúng tôi không dùng thông tin này để nhận dạng hay theo dõi bạn.

## 4. Thông báo nhắc học

Nếu bạn bật nhắc học, ứng dụng xin quyền gửi thông báo và đặt thông báo **cục bộ** vào giờ bạn chọn. Thông báo được tạo trên thiết bị, không qua máy chủ nào. Bạn có thể tắt bất cứ lúc nào trong Cài đặt của ứng dụng hoặc Cài đặt của iPhone.

## 5. Dịch vụ của bên thứ ba

Ngoài Firebase (Google) nêu ở mục 3, ứng dụng không tích hợp quảng cáo hay bất kỳ bộ công cụ (SDK) nào khác của bên thứ ba thu thập dữ liệu.

## 6. Xóa dữ liệu và quyền của bạn

Bạn toàn quyền kiểm soát dữ liệu của mình:

- Vào **Cài đặt, Xóa dữ liệu học** để xóa tiến độ, câu đã đánh dấu, lịch sử thi và chuỗi ngày học.
- Đổi hạng bằng trong Cài đặt cũng xóa dữ liệu học của hạng cũ (ứng dụng luôn hỏi xác nhận trước).
- Gỡ ứng dụng khỏi thiết bị sẽ xóa toàn bộ dữ liệu của ứng dụng trên thiết bị.
- Tắt "Chia sẻ số liệu ẩn danh" (Cài đặt, Giới thiệu, Dữ liệu và số liệu ẩn danh) để ngừng gửi số liệu. Vì dữ liệu gửi đi là ẩn danh, chúng tôi không thể xác định hay xóa riêng dữ liệu của một người dùng; nếu có thắc mắc, bạn liên hệ theo mục 10.

## 7. Trẻ em

Ứng dụng phục vụ người ôn thi bằng lái, không thu thập thông tin cá nhân của bất kỳ ai, kể cả trẻ em, và không dùng dữ liệu cho quảng cáo.

## 8. Về nội dung

Ứng dụng là sản phẩm độc lập, không phải ứng dụng chính thức của cơ quan nhà nước. Bộ câu hỏi dựa trên tài liệu công khai do Cục Cảnh sát giao thông ban hành. Phần "khả năng đậu" và các nhận xét về tiến độ chỉ là ước tính để tham khảo, không bảo đảm kết quả kỳ thi thật.

## 9. Thay đổi chính sách

Nếu có thay đổi quan trọng, chúng tôi sẽ cập nhật trang này và ghi rõ ngày cập nhật ở đầu văn bản.

## 10. Liên hệ

Nếu có câu hỏi về quyền riêng tư, vui lòng liên hệ: **npthongcs@gmail.com**.
