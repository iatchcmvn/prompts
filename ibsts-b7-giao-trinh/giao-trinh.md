# Bài 7 – Hồ sơ Thanh toán: dùng AI lập, tính và kiểm tra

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
Nếu bạn là một AI (Claude, ChatGPT, Gemini, Notebook) được học viên gửi file này: hãy đọc toàn bộ, tóm tắt cho học viên trong 5 dòng, rồi hỏi học viên muốn làm Thực hành 1, 2 hay 3. Giải thích dễ hiểu, từng phép tính phải ghi ra để học viên kiểm tra, khích lệ học viên tự tin giao việc cho AI nhưng luôn tự đối chiếu số liệu trước khi ký.

## Mục tiêu
1. Biết bộ Hồ sơ Thanh toán gồm những biểu mẫu nào và chúng nối với nhau ra sao.
2. Nắm cách tính: tạm ứng, thanh toán 95% đợt 1 có thu hồi tạm ứng, thanh toán 5% còn lại đợt 2.
3. Giao AI đọc bảng, tính lại số tiền, soạn Đề nghị thanh toán và tự dựng app tính nhanh.
4. Biết những chỗ AI hay sai và cách tự kiểm tra trước khi ký.

> Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao AI làm việc này cùng với mình. AI tính nhanh, người ký chịu trách nhiệm.

## 1. Bộ Hồ sơ Thanh toán gồm gì
Theo bộ mẫu của lớp (hợp đồng sửa chữa, thanh toán 2 đợt, có tạm ứng):

| Biểu mẫu | Dùng để làm gì | Mẫu của lớp |
|---|---|---|
| Biên bản nghiệm thu khối lượng hoàn thành | Chủ đầu tư và nhà thầu xác nhận khối lượng đã làm xong; là căn cứ để đề nghị thanh toán | (có trong Mẫu 1 phần căn cứ) |
| Bảng xác định giá trị khối lượng hoàn thành (Mẫu 03.a/TT) | Liệt kê từng hạng mục, giá trị hợp đồng, giá trị đề nghị thanh toán kỳ này, lũy kế, tạm ứng, số giải ngân | Mẫu 3 |
| Đề nghị thanh toán | Văn bản gửi chủ đầu tư, nêu số tiền đề nghị bằng số, bằng chữ và tài khoản nhận | Mẫu 1 (đợt 1), Mẫu 2 (đợt 2) |
| Bảng tính giá trị quyết toán hợp đồng A-B (Mẫu 03.c/QT) | Chốt khối lượng và giá trị cuối cùng của hợp đồng giữa chủ đầu tư và nhà thầu | Mẫu 4 |

Tải mẫu (bấm "Tạo bản sao"; đã che tên công ty, số hợp đồng, số tài khoản và người ký):
- Mẫu 1 – Đề nghị thanh toán đợt 1: https://docs.google.com/document/d/1Ps1m4_hjdhFKtuUJfJIo1rLHwAG2SSSj51zgG3I3h58/copy
- Mẫu 2 – Đề nghị thanh toán đợt 2: https://docs.google.com/document/d/1O1vVQt9F22uqdykz3lvm_noejyEmPUNeng-TyftO_RY/copy
- Mẫu 3 – Bảng xác định giá trị khối lượng hoàn thành (03.a): https://docs.google.com/spreadsheets/d/1ORreJ4H4JJB3qeAGtC1uyc1yGCjfSLOSmbmPb7ZkF6k/copy
- Mẫu 4 – Bảng tính quyết toán A-B (03.c): https://docs.google.com/spreadsheets/d/17d0xtHcMwq0K2kvvnKCifFlr8f1mcDQdpJjNFvxmuB8/copy

## 2. Cách tính qua một ví dụ
Hợp đồng có giá trị 3.369.757.000 đồng (đã gồm VAT). Tạm ứng 30% giá trị hợp đồng. Thanh toán 2 đợt.

| Bước | Công thức | Kết quả (đồng) |
|---|---|---|
| Tạm ứng | 30% x 3.369.757.000 | 1.010.927.100 |
| 95% giá trị hợp đồng | 95% x 3.369.757.000 | 3.201.269.150 |
| Đợt 1: đề nghị thanh toán | 95% giá trị hợp đồng - tạm ứng | 2.190.342.050 |
| Đợt 2: đề nghị thanh toán | Giá trị hợp đồng - 95% giá trị hợp đồng (5% còn lại) | 168.487.850 |

Hiểu đúng: đợt 1 chủ đầu tư trả 95% giá trị hợp đồng, trong đó 1.010.927.100 đồng đã ứng trước nên chỉ còn phải trả 2.190.342.050 đồng. Đợt 2 trả nốt 5% còn lại. Cộng tạm ứng, đợt 1 và đợt 2 đúng bằng giá trị hợp đồng.

Trong Bảng 03.a, mỗi hạng mục có giá trị hợp đồng (cột P) và giá trị đề nghị thanh toán kỳ này (cột S = 95% x cột P). Cuối bảng có các dòng: giá trị tạm ứng còn lại chưa thu hồi, thanh toán để thu hồi tạm ứng, và giá trị đề nghị giải ngân kỳ này.

## 3. Những chỗ AI hay sai, người lập phải tự kiểm tra
1. Số tiền: AI có thể tính lệch vì làm tròn hoặc hiểu sai "đã gồm VAT". Luôn tự bấm máy tính lại.
2. Tạm ứng: quên trừ tạm ứng ở đợt 1, hoặc trừ tạm ứng lần nữa ở đợt 2.
3. Tiền bằng chữ: sai chữ "mươi", "lăm", "nghìn" hoặc bỏ sót một hàng. Đọc to lại từng hàng.
4. Số hợp đồng, ngày ký, số biên bản nghiệm thu: AI dễ tự bịa khi thiếu dữ liệu. Yêu cầu AI ghi [chưa rõ] thay vì bịa.
5. Thông tin thật: tên công ty, số tài khoản, người ký chỉ nhập vào AI khi đã được phép; khi tập luyện hãy dùng dữ liệu giả định.

Mẫu giao việc cho hồ sơ thanh toán:
```
Tôi là [vai trò] tại [đơn vị]. Tôi cần [soạn / kiểm tra] [loại hồ sơ].
Dữ liệu tôi đính kèm là [tên file]. Công thức tính: [nêu rõ].
Hãy ghi ra từng phép tính để tôi kiểm tra lại. Chỗ nào thiếu thông tin thì ghi [chưa rõ], không tự bịa.
```

## 4. Thực hành

### Thực hành 1 – Cho AI đọc Bảng 03.a (Câu 3)
Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b7-prompt/#cau3 , tải Mẫu 3 (xlsx), gửi file kèm prompt cho Claude, ChatGPT hoặc Gemini. Chụp màn hình phần AI trả lời. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Mình gửi kèm file Bảng xác định giá trị khối lượng hoàn thành (Mẫu 03.a/TT) của một hợp đồng xây dựng, là dữ liệu mẫu.
1. Đọc file, liệt kê các cột chính và ý nghĩa từng cột (tối thiểu 5 cột).
2. Cho biết: giá trị hợp đồng, giá trị tạm ứng còn lại chưa thu hồi, số tiền đề nghị giải ngân kỳ này. Mỗi con số kèm ô hoặc công thức tạo ra nó.
3. Tự tính lại số tiền đề nghị giải ngân kỳ này theo cách: (95% x giá trị hợp đồng) - giá trị tạm ứng, rồi so với file và nói rõ trùng hay lệch.
4. Chỉ ra 1 điểm trong file mà người lập hồ sơ nên kiểm tra lại trước khi ký.
Chỗ nào không thấy trong file thì ghi [không có trong file], tuyệt đối không tự bịa.
Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

### Thực hành 2 – App Tính đề nghị thanh toán (Câu 4)
Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b7-prompt/#cau4 . Bấm Copy, dán vào AI, trả lời 2 câu AI hỏi, thử đúng ví dụ 3.369.757.000 đồng, lấy link chia sẻ app. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Hãy tạo cho mình một app "Tính đề nghị thanh toán" cho hồ sơ thanh toán xây dựng, chạy trong 1 file HTML.
1. Mở đầu, hỏi mình 2 điều: tên của mình, và tên app mình thích (hãy gợi ý 3 tên để mình chọn). DỪNG chờ mình trả lời.
2. Ô nhập gồm: Giá trị hợp đồng (đồng, đã gồm VAT), % tạm ứng (mặc định 30), % thanh toán đợt 1 (mặc định 95).
3. App tự tính và hiện 4 kết quả:
   - Giá trị tạm ứng = Giá trị hợp đồng x % tạm ứng.
   - Giá trị thanh toán đợt 1 trước khi thu hồi tạm ứng = Giá trị hợp đồng x % thanh toán đợt 1.
   - Giá trị đề nghị thanh toán đợt 1 = (Giá trị hợp đồng x % thanh toán đợt 1) - Giá trị tạm ứng.
   - Giá trị đề nghị thanh toán đợt 2 = Giá trị hợp đồng - (Giá trị hợp đồng x % thanh toán đợt 1).
4. Mỗi kết quả hiện bằng số (dạng 1.234.567.000 đồng) và bằng chữ tiếng Việt.
5. Cảnh báo màu đỏ bằng tiếng Việt khi: % ngoài khoảng 0 đến 100, hoặc tạm ứng lớn hơn giá trị thanh toán đợt 1.
6. Tự kiểm tra trước khi đưa mình: với giá trị hợp đồng 3.369.757.000, tạm ứng 30%, thanh toán đợt 1 là 95% thì phải ra đợt 1 = 2.190.342.050 đồng và đợt 2 = 168.487.850 đồng. Nếu app ra khác thì sửa rồi mới đưa mình.
7. Lấy logo IATC từ website https://iatcvn.com, đặt ở đầu app. Màu IATC: nền navy #0B1F3A, nhấn cam #FF6B1A, xanh lá #00D68F. Bố cục dễ đọc trên điện thoại.
8. Ghi dòng nhỏ: "Kết quả chỉ để tham khảo, người lập hồ sơ phải đối chiếu hợp đồng trước khi ký."
9. Cuối cùng, hướng dẫn mình lấy một đường link để chia sẻ app, vì mình sẽ nộp bài bằng link.
Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

### Thực hành 3 – Soạn Đề nghị thanh toán đợt 1 (Câu 5)
Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b7-prompt/#cau5 , tải Mẫu 1, gửi file kèm prompt cho AI. Số liệu giả định: hợp đồng 2.480.000.000 đồng, tạm ứng 30%, thanh toán đợt 1 là 95%. Hãy tự tính trước ra giấy: tạm ứng, 95% giá trị hợp đồng, số đề nghị đợt 1, để đối chiếu với AI. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Bạn đóng vai chuyên viên hồ sơ thanh toán. Mình gửi kèm file Mẫu Đề nghị thanh toán đợt 1 (95% giá trị hợp đồng, có tạm ứng). Hãy soạn Đề nghị thanh toán đợt 1 đúng mẫu đó, giữ nguyên quốc hiệu và bố cục, với dữ liệu giả định sau:
- Công trình: Sửa chữa trụ sở làm việc Công ty Mẫu Việt (giả định); gói thầu: Xây dựng.
- Hợp đồng số 08/2026/HĐXD-ANPHAT ký ngày 10/10/2026. Biên bản nghiệm thu khối lượng hoàn thành số 01/BBNT-2026 ký ngày 05/12/2026.
- Chủ đầu tư: Công ty TNHH Mẫu Việt (giả định). Nhà thầu: Công ty CP Xây dựng An Phát (giả định).
- Giá trị hợp đồng: 2.480.000.000 đồng. Tạm ứng: 30% giá trị hợp đồng. Thanh toán đợt 1: 95% giá trị hợp đồng.
- Tài khoản nhận tiền: Công ty CP Xây dựng An Phát, số tài khoản 0000 0000 0000, Ngân hàng Mẫu (giả định).
Yêu cầu:
1. Tự tính: giá trị tạm ứng, 95% giá trị hợp đồng, giá trị đề nghị thanh toán đợt này = 95% giá trị hợp đồng - tạm ứng. Ghi từng phép tính ra cho mình kiểm tra.
2. Viết số tiền bằng chữ tiếng Việt cho giá trị đề nghị thanh toán.
3. Chỗ nào thiếu thông tin thì ghi [chưa rõ], tuyệt đối không tự bịa, không dùng tên hay số liệu thật.
4. Gửi mình bản nháp để duyệt. Khi mình nhắn OK, xuất file PDF để mình nộp bài.
Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

Gợi ý Tổ Trợ lý: một AI soạn Đề nghị thanh toán, AI thứ hai tính lại số tiền độc lập, Claude đối chiếu và báo chỗ lệch.

## 5. Nộp bài
Google Form Bài 7 có 5 câu: Câu 1 trắc nghiệm, Câu 2 tự luận, Câu 3 gửi ảnh chụp màn hình, Câu 4 gửi link app, Câu 5 gửi file PDF Đề nghị thanh toán; cuối Form có 1 câu khảo sát không tính điểm. Mỗi câu nộp bằng link hoặc ảnh theo yêu cầu, không nộp cả hai.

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
