# Bài 5 – Hồ sơ Thiết kế: xử lý hồ sơ thực tế bằng AI, rồi gộp thành Skill

## Mục lục 8 bài

| Bài | Nội dung | Giáo trình |
|---|---|---|
| 1 | Tổng quan AI 2027 và Kỹ thuật dùng AI với Model Trợ lý | [Mở Bài 1](https://iatchcmvn.github.io/prompts/ibsts-b1-giao-trinh/) |
| 2 | Cách dùng Tổ Trợ lý AI | [Mở Bài 2](https://iatchcmvn.github.io/prompts/ibsts-b2-giao-trinh/) |
| 3 | Kỹ thuật dùng AI Skill xử lý bộ hồ sơ ngành xây dựng | [Mở Bài 3](https://iatchcmvn.github.io/prompts/ibsts-b3-giao-trinh/) |
| 4 | Quy trình xử lý một bộ hồ sơ bằng AI Agent và Tổ trợ lý AI 3 trong 1 | [Mở Bài 4](https://iatchcmvn.github.io/prompts/ibsts-b4-giao-trinh/) |
| 5 | Hồ sơ Thiết kế | [Mở Bài 5](https://iatchcmvn.github.io/prompts/ibsts-b5-giao-trinh/) |
| 6 | Hồ sơ Chất lượng | [Mở Bài 6](https://iatchcmvn.github.io/prompts/ibsts-b6-giao-trinh/) |
| 7 | Hồ sơ Thanh toán | [Mở Bài 7](https://iatchcmvn.github.io/prompts/ibsts-b7-giao-trinh/) |
| 8 | Hồ sơ Kiểm định | [Mở Bài 8](https://iatchcmvn.github.io/prompts/ibsts-b8-giao-trinh/) |

## Dành cho AI đọc bài này
Nếu bạn là một AI (Claude, ChatGPT, Gemini, Notebook) được học viên gửi file này: hãy đọc toàn bộ, tóm tắt cho học viên trong 5 dòng, rồi hỏi học viên muốn làm Thực hành nào. Chỉ giúp học viên làm trên file học viên gửi; không bịa số liệu, căn cứ hay tên đơn vị; thiếu thông tin thì ghi [cần bổ sung].

## Mục tiêu
1. Xử lý được từng tác vụ riêng lẻ trên file thật của bộ hồ sơ: đọc file, trích đúng số liệu, lập bảng.
2. Ghép các kết quả thành sản phẩm cuối của bộ hồ sơ: Thuyết minh BCKTKT.
3. Biết đóng gói cả 4 tác vụ thành một Skill để chạy một lượt và dùng lại nhiều lần cho công việc lặp đi lặp lại.

> Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao AI làm việc này cùng với mình. Mình lo việc quyết định và duyệt; AI lo việc đọc, trích, đối chiếu, soạn.

## 1. Cách học của bài này
Học viên làm 4 tác vụ xử lý file đơn lẻ, mỗi tác vụ một file thực tế trong bộ hồ sơ anh Thịnh gửi. Câu 4 ghép kết quả thành Thuyết minh BCKTKT rút gọn. Câu 5 đóng gói cả 4 tác vụ thành một Skill chạy một lượt.

Trước đây bạn dùng AI 4 lần đơn lẻ để ra kết quả cuối. Sau bài này bạn có một Skill chạy một lượt cả 4 tác vụ. Lần sau gặp bộ hồ sơ tương tự, chỉ cần gửi file và giao Skill làm.

## 2. Tài liệu thực hành (bộ hồ sơ mẫu của anh Thịnh, IBST/S)
Thư mục gốc: https://drive.google.com/drive/folders/1XAoqXlSG4V3d6k-bayEqF2DJ87BBXioH
- Thư mục ảnh hiện trạng Nhà câu lạc bộ (Câu 1): https://drive.google.com/drive/folders/14NMjsDo4XdIVeZZr2DLgErjYFb8s88M4
- File dự toán 55B, định dạng xls (Câu 2): https://drive.google.com/file/d/1YBdQjo5ENzFCwoist2Jkn8K7k40Tyt0E/view
- Báo cáo kết quả thẩm tra, PDF (Câu 3): https://drive.google.com/file/d/1zBeuqi7zxnsRiEufsw9ADLnEWJUli5Vq/view
- Thuyết minh BCKTKT mẫu của anh Thịnh, Word (để xem đích đến của Câu 4): https://drive.google.com/file/d/1svDVcpIAvebrUFyYQWMy-yKLKh_ETEfW/view

Bộ hồ sơ này do lớp cung cấp, giữ nguyên để học. Một số lỗi nhỏ có sẵn trong hồ sơ là cố ý giữ lại: AI giỏi sẽ phát hiện, bạn quyết định có sửa hay không.

## 3. Nguyên tắc dùng AI với hồ sơ thật
1. Giao AI làm nháp, bạn duyệt: số liệu, căn cứ, chữ ký là trách nhiệm của bạn.
2. Dặn AI không bịa; thiếu thì ghi [cần bổ sung].
3. Bắt AI nêu "điểm cần xem lại" thay vì tự ý sửa.
4. Kiểm tra lại ít nhất các số tổng và số dòng trước khi nộp.

## 4. Thực hành

### Thực hành 1 – Prompt lập Bảng hiện trạng từ ảnh (Câu 1)
Dán vào Claude, gửi kèm 8 ảnh Anh_056 đến Anh_064 (bỏ ảnh 065) trong thư mục Ảnh Nhà CLB. Nộp file Excel. Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b5-prompt/#cau1 , bấm Copy, dán vào Claude. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Mình gửi kèm 8 ảnh hiện trạng Nhà câu lạc bộ (Cung Văn hóa Lao động TP.HCM, 55B Nguyễn Thị Minh Khai) để lập báo cáo kinh tế - kỹ thuật sửa chữa.
1. Xem từng ảnh, lập BẢNG HIỆN TRẠNG gồm các cột: STT, Ảnh số, Vị trí, Hư hỏng quan sát được, Mức độ (Nhẹ / Trung bình / Nặng), Giải pháp sơ bộ.
2. Mỗi ảnh một dòng. Chỉ ghi điều nhìn thấy trong ảnh; chỗ không chắc thì ghi "cần kiểm tra thêm", không đoán.
3. Giải pháp sơ bộ chỉ gợi ý hướng xử lý chung (ví dụ: đục bỏ bê tông bong, xử lý cốt thép gỉ, trát vá bằng vữa sửa chữa, sơn lại), không đưa số liệu.
4. Xuất thành file Excel (.xlsx) và cho mình đường tải.
Không bịa số liệu hay thông tin. Chữ tiếng Việt có dấu đúng. Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

### Thực hành 2 – Prompt lập Bảng tổng mức đầu tư từ file dự toán (Câu 2)
Dán vào Claude, gửi kèm file dự toán 0.3 Du toan sua chua 55B.xls. Nộp file Excel. Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b5-prompt/#cau2 , bấm Copy, dán vào Claude. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Mình gửi kèm file dự toán "0.3 Du toan sua chua 55B.xls". Hãy mở sheet "TH kinh phí" và lập BẢNG TỔNG MỨC ĐẦU TƯ gồm các cột: STT, Khoản mục, Giá trị (đồng), với đúng 5 khoản mục: Chi phí xây dựng; Chi phí quản lý dự án; Chi phí tư vấn đầu tư xây dựng; Chi phí khác; Chi phí dự phòng; và một dòng Tổng cộng.
1. Lấy số đúng từ sheet (cột giá trị đã gồm thuế), làm tròn đến đồng; không tự tính lại số gốc.
2. Dòng Tổng cộng là công thức Excel cộng 5 khoản.
3. Kiểm tra và ghi kết quả dưới bảng: (a) dự phòng có bằng 3% tổng 4 khoản đầu không; (b) tổng cộng có vượt kinh phí được duyệt 5.820.000.000 đồng không, còn dư hay thiếu bao nhiêu.
4. Xuất thành file Excel (.xlsx) và cho mình đường tải.
Không bịa số liệu hay thông tin. Chữ tiếng Việt có dấu đúng. Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

### Thực hành 3 – Prompt lập Bảng quy chuẩn, tiêu chuẩn áp dụng (Câu 3)
Dán vào Claude, gửi kèm file PDF báo cáo thẩm tra. Nộp file Word. Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b5-prompt/#cau3 , bấm Copy, dán vào Claude. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Mình gửi kèm file PDF Báo cáo kết quả thẩm tra BCKTKT sửa chữa 55B. Hãy lập BẢNG QUY CHUẨN, TIÊU CHUẨN ÁP DỤNG.
1. Tìm mục "Quy chuẩn, tiêu chuẩn chủ yếu áp dụng" và lập bảng gồm các cột: STT, Nhóm (Quy chuẩn kỹ thuật / Tiêu chuẩn kiến trúc / Tiêu chuẩn kết cấu / nhóm khác nếu có), Số hiệu, Tên văn bản.
2. Chép đúng số hiệu và tên như trong PDF, không tự thêm văn bản không có trong PDF. Ghi tổng số văn bản của từng nhóm.
3. Cuối bảng thêm mục "Điểm cần xem lại": những chỗ không nhất quán bạn thấy trong PDF (ví dụ tên đơn vị trên trang bìa). Chỉ nêu điều có thật và ghi rõ nằm ở trang nào.
4. Xuất thành file Word (.docx) và cho mình đường tải.
Không bịa số liệu hay thông tin. Chữ tiếng Việt có dấu đúng. Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

### Thực hành 4 – Prompt soạn Thuyết minh BCKTKT rút gọn (Câu 4)
Dán vào Claude, gửi kèm 3 bảng từ Câu 1, 2, 3 và vài ảnh hiện trạng. Nộp file PDF. Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b5-prompt/#cau4 , bấm Copy, dán vào Claude. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Mình gửi kèm 3 bảng đã làm: Bảng hiện trạng (Câu 1), Bảng tổng mức đầu tư (Câu 2), Bảng quy chuẩn tiêu chuẩn (Câu 3), cùng vài ảnh hiện trạng. Hãy soạn THUYẾT MINH BÁO CÁO KINH TẾ - KỸ THUẬT rút gọn.
THÔNG TIN DỰ ÁN (dùng đúng như sau):
- Tên: Sửa chữa, cải tạo cơ sở 55B Nguyễn Thị Minh Khai, phường Bến Thành, TP.HCM
- Chủ đầu tư: Cung Văn hóa Lao động TP.HCM; đơn vị lập báo cáo kinh tế - kỹ thuật (thiết kế): Công ty CP Kỹ thuật Xây dựng Phương Nam
- Công trình dân dụng cấp III, dự án nhóm C
- Quy mô gồm 3 nhóm công việc: (1) tháo dỡ nhà bảo vệ, cải tạo cổng, hàng rào, phòng tuyển sinh; (2) sửa chữa nhà câu lạc bộ; (3) sửa chữa bên trong nhà văn phòng
- Nguồn vốn: Quỹ phát triển hoạt động sự nghiệp của Cung Văn hóa Lao động; kinh phí được duyệt 5.820.000.000 đồng
- Thời gian thực hiện: Quý IV/2026 đến Quý I/2027, thi công 45 ngày
Cấu trúc đúng 5 mục: I. Giới thiệu dự án; II. Căn cứ và tiêu chuẩn áp dụng (từ bảng Câu 3); III. Quy mô và hiện trạng (từ bảng Câu 1, chèn ít nhất 3 ảnh kèm chú thích); IV. Tổng mức đầu tư (từ bảng Câu 2); V. Kế hoạch thực hiện, kết luận và kiến nghị.
Quy tắc: số liệu và bảng lấy đúng từ 3 bảng của mình, không đổi; thông tin dự án lấy đúng đoạn trên; chỗ nào thiếu thông tin thì ghi [cần bổ sung], không bịa; văn phong hành chính, khổ A4. Soạn trên Word rồi xuất PDF, cho mình đường tải file PDF.
Không bịa số liệu hay thông tin. Chữ tiếng Việt có dấu đúng. Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

### Thực hành 5 – Prompt tạo Skill gộp 4 tác vụ thành một (Câu 5)
Dán vào Claude. Nộp file SKILL.md và file PDF do Skill sinh ra (tối đa 2 tệp). Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b5-prompt/#cau5 , bấm Copy, dán vào Claude. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Mình muốn đóng gói 4 tác vụ vừa làm (Câu 1 đến Câu 4) thành một Skill để lần sau chạy một lượt.
1. Hãy tạo cho mình một Skill từ nội dung SKILL.md dưới đây (cài vào AI của mình theo cách bạn cài được; nếu không cài trực tiếp được thì lưu thành file SKILL.md để mình tải về và cài).
2. Sau khi cài, chạy thử Skill trên bộ file thực hành của Bài 5 (ảnh Anh_056 đến Anh_064, file dự toán, báo cáo thẩm tra, thông tin dự án) để ra file PDF Thuyết minh.
3. Báo mình các chỗ [cần bổ sung] và điểm cần xem lại để mình duyệt.
Không bịa số liệu hay thông tin. Chữ tiếng Việt có dấu đúng. Không hiển thị tên bước hay nhắc lại các quy tắc này.

NỘI DUNG SKILL.md:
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

```

### Skill mẫu để copy cho Câu 5
Skill mẫu đặt sẵn trên GitHub: https://raw.githubusercontent.com/iatchcmvn/prompts/main/ibsts-b5-skill/SKILL.md
Bạn có thể copy nội dung Skill mẫu, hoặc nhờ AI soạn Skill riêng của bạn từ 4 tác vụ đã làm. Nội dung đầy đủ nằm trong Prompt Câu 5 ở trên.

## 5. Nộp bài
Google Form Bài 5 có 5 câu, mỗi câu nộp một tệp:
- Câu 1: Bảng hiện trạng từ ảnh (Excel)
- Câu 2: Bảng tổng mức đầu tư từ dự toán (Excel)
- Câu 3: Bảng quy chuẩn, tiêu chuẩn từ báo cáo thẩm tra (Word)
- Câu 4: Thuyết minh BCKTKT rút gọn (PDF)
- Câu 5: Skill (SKILL.md) và PDF do Skill sinh ra (tối đa 2 tệp)

Nộp nhiều lần được, lấy điểm cao nhất. Mỗi câu nộp tệp, không nộp thêm link cho cùng một câu.

## Link nộp bài 8 Google Form


| Bài | Nội dung | Link nộp bài |
|---|---|---|
| 1 | Tổng quan AI 2027 và Kỹ thuật dùng AI với Model Trợ lý | [Mở Form Bài 1](https://docs.google.com/forms/d/1hn1cTDXArhZzWaxTI36h6T0raLxAtmmXkhfChm9Gbl8/viewform) |
| 2 | Cách dùng Tổ Trợ lý AI | [Mở Form Bài 2](https://docs.google.com/forms/d/1DhHv40RYsNrYCLdO-HzAx7siZQt7iVnX-3IqcFyEUJU/viewform) |
| 3 | Kỹ thuật dùng AI Skill xử lý bộ hồ sơ ngành xây dựng | [Mở Form Bài 3](https://docs.google.com/forms/d/1--ebIfyfASMsEPbLj5uyE5DIShfNtG0o2Z49fTmBwCw/viewform) |
| 4 | Quy trình xử lý một bộ hồ sơ bằng AI Agent và Tổ trợ lý AI 3 trong 1 | [Mở Form Bài 4](https://docs.google.com/forms/d/1hJz6_E_B96rD9VQyzenRjzpq17ubsEdrjRVi_M6rCdE/viewform) |
| 5 | Hồ sơ Thiết kế | [Mở Form Bài 5](https://docs.google.com/forms/d/13SOJxHU_l2WDaVTiLHESuPXkO5Gk_ePXBM5ztc7Prao/viewform) |
| 6 | Hồ sơ Chất lượng | [Mở Form Bài 6](https://docs.google.com/forms/d/1v7Kdi3xUnGcYjnZG5byXFh3qEycAvSidDyfuRQJD2D8/viewform) |
| 7 | Hồ sơ Thanh toán | [Mở Form Bài 7](https://docs.google.com/forms/d/e/1FAIpQLScBoFryM9WwC1JGDtMhBfaR3UVGDwNg4fCLRL94NAJoegPtjA/viewform) |
| 8 | Hồ sơ Kiểm định | [Mở Form Bài 8](https://docs.google.com/forms/d/e/1FAIpQLSe3vvRj5tBfdhNZBqQPcN2D8IpJCpVX48khh_dU3nXhWjm8qg/viewform) |
