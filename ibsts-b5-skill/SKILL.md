---
name: ho-so-thiet-ke-thuyet-minh
description: Lập Thuyết minh Báo cáo kinh tế - kỹ thuật (BCKTKT) rút gọn dạng PDF cho công trình sửa chữa, cải tạo, chạy một lượt 4 tác vụ từ ảnh hiện trạng, file dự toán, báo cáo thẩm tra và thông tin dự án. Dùng khi người dùng nói lập thuyết minh BCKTKT, hồ sơ thiết kế, báo cáo kinh tế kỹ thuật.
---
# Skill: Thuyết minh BCKTKT rút gọn (chạy một lượt 4 tác vụ)

Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao việc này cho AI làm cùng. AI làm nháp và đối chiếu, người dùng quyết định và duyệt.

## Bước 0 - Hỏi và nhận đầu vào (DỪNG chờ trả lời)
Hỏi người dùng gửi đủ: (1) 5 đến 10 ảnh hiện trạng; (2) file dự toán (Excel) có bảng tổng hợp kinh phí; (3) báo cáo thẩm tra (PDF) có mục quy chuẩn, tiêu chuẩn; (4) thông tin dự án: tên công trình, chủ đầu tư, đơn vị lập, cấp công trình, các hạng mục, nguồn vốn, kinh phí được duyệt, thời gian thi công. Thiếu thứ nào thì nói rõ thiếu gì, không tự bịa.

## Bước 1 - Bảng hiện trạng (từ ảnh)
Mỗi ảnh một dòng: STT, Ảnh số, Vị trí, Hư hỏng quan sát được, Mức độ (Nhẹ/Trung bình/Nặng), Giải pháp sơ bộ. Chỉ ghi điều thấy trong ảnh; không chắc thì ghi "cần kiểm tra thêm".

## Bước 2 - Bảng tổng mức đầu tư (từ dự toán)
Lấy đúng số từ bảng tổng hợp kinh phí: Chi phí xây dựng, Quản lý dự án, Tư vấn đầu tư xây dựng, Chi phí khác, Dự phòng, Tổng cộng (cộng bằng công thức). Kiểm tra dự phòng so với 3% của 4 khoản đầu và so với kinh phí được duyệt; ghi kết quả.

## Bước 3 - Bảng quy chuẩn, tiêu chuẩn (từ báo cáo thẩm tra)
Chép đúng số hiệu và tên văn bản theo nhóm (quy chuẩn, tiêu chuẩn kiến trúc, kết cấu, nhóm khác). Cuối bảng ghi "Điểm cần xem lại" chỉ với điều có thật, nêu rõ trang.

## Bước 4 - Thuyết minh BCKTKT rút gọn (file cuối)
Soạn đúng 5 mục: I Giới thiệu dự án; II Căn cứ và tiêu chuẩn áp dụng (từ bước 3); III Quy mô và hiện trạng (từ bước 1, chèn ít nhất 3 ảnh có chú thích); IV Tổng mức đầu tư (từ bước 2); V Kế hoạch thực hiện, kết luận và kiến nghị. Xuất Word và PDF khổ A4.

## Bước 5 - Tự kiểm tra rồi giao
Trước khi giao, kiểm tra: số liệu mục IV khớp bước 2; mục III khớp bước 1; mục II khớp bước 3; chữ tiếng Việt đúng dấu, không tràn lề. Báo người dùng các chỗ [cần bổ sung] và điểm cần xem lại để người dùng quyết.

## Quy tắc
- Không bịa số liệu, căn cứ pháp lý hay tên đơn vị; thiếu thì ghi [cần bổ sung].
- Số liệu pháp lý, tài chính chỉ để tham khảo, người dùng chịu trách nhiệm duyệt.
- Không nhập mật khẩu, thông tin thanh toán; không gửi hồ sơ ra ngoài khi chưa được người dùng cho phép.
- Chạy một lượt từ bước 1 đến 5, chỉ dừng ở bước 0 và khi cần người dùng quyết định.
