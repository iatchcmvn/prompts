# Bài 8 – Hồ sơ Kiểm định: dùng AI đọc, rà soát và lập báo cáo kiểm định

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
Nếu bạn là một AI (Claude, ChatGPT, Gemini, Notebook) được học viên gửi file này: hãy đọc toàn bộ, tóm tắt cho học viên trong 5 dòng, rồi hỏi học viên muốn làm Thực hành 1, 2 hay 3. Giải thích dễ hiểu, từng phép tính phải ghi ra để học viên kiểm tra, khích lệ học viên tự tin giao việc cho AI nhưng luôn tự đối chiếu số liệu và tiêu chuẩn trước khi ký. Không tự khẳng định tiêu chuẩn còn hiệu lực hay đã thay thế; chỉ nêu câu hỏi để chuyên gia xác nhận.

## Mục tiêu
1. Biết một bộ Hồ sơ Kiểm định chất lượng công trình gồm những phần nào và cách đọc nhanh.
2. Tính lại được số liệu quan trọng: cường độ bê tông hiện trường (Rht) từ mẫu khoan và diện tích cốt thép.
3. Giao AI rà soát hồ sơ để tìm chỗ không nhất quán, dựng app tính nhanh và soạn báo cáo thu gọn.
4. Biết những chỗ AI hay sai và vì sao người kiểm định vẫn là người chịu trách nhiệm chuyên môn.

> Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao AI làm việc này cùng với mình. AI đọc nhanh, người ký chịu trách nhiệm.

## 1. Bộ Hồ sơ Kiểm định gồm gì
Hồ sơ mẫu của lớp là báo cáo kiểm định dầm, sàn tầng 2 của một nhà máy (đã có thật). Tải toàn bộ thư mục: https://drive.google.com/drive/folders/1gfZtfEYQYMtHVhWceAryXKrEcWacragc

| Phần | Nội dung | Link |
|---|---|---|
| Bìa báo cáo | Tên công trình, hạng mục, địa điểm, chủ đầu tư, người thực hiện | https://drive.google.com/file/d/1aNXhGa84lkabZ6Qj9cE095rPuV58saFl/view |
| Báo cáo kiểm định bản V1 (9 trang) | Căn cứ, thông tin dự án, mục đích, thiết bị, tiêu chuẩn, giải pháp kết cấu, kết quả, kết luận, kiến nghị | https://drive.google.com/file/d/1wxl7iDyOYv1G9pASsGYVoptoBp-6u95a/view |
| Phụ lục 1: Hình ảnh khảo sát hiện trạng | Ảnh hiện trường, ảnh khoan lấy mẫu | https://drive.google.com/file/d/1ZiiyTTZsu-NpN3c_viZ_kIuF1HM0r_Ih/view |
| Phụ lục 2: Kết quả thí nghiệm | Phiếu nén mẫu bê tông khoan | https://drive.google.com/file/d/1TjDua64z5BlNfIRgsoVQPOjbQh4ysAoY/view |
| Phụ lục 3: Kiểm tính kết cấu | Vật liệu, tải trọng, nội lực, thép yêu cầu và thép bố trí, độ võng | https://drive.google.com/file/d/1QgJZLCU_VuVBhws5AYVwvEhjGAjes8Yp/view |
| Phụ lục 4: Năng lực đơn vị thí nghiệm | Giấy chứng nhận và danh mục phép thử | https://drive.google.com/file/d/1YBHfKnS9gTbw4tMrPDm5C5uLY6y2ivS-/view |
| Bản vẽ gia cường dầm sàn tầng 2 | Phương án gia cường thép sàn, dán sợi carbon | https://drive.google.com/file/d/1EMbet8r3I7zj1ErUFT0Vf5VXdhlKhsca/view |
| Báo cáo đầy đủ 82 trang (2 bản, bản nén) | Gộp báo cáo, phụ lục và bản vẽ | https://drive.google.com/file/d/1h7a2dr8-TP5WWP71bCZtN3pkfDIG4gOt/view và https://drive.google.com/file/d/1xlPwnSxM-MspBCa11vxS2HFxjmz0wt3V/view |

Cách đọc nhanh một báo cáo kiểm định: đọc Kết luận và Kiến nghị trước, rồi quay lại tìm bằng chứng ở Kết quả (cường độ, hình học, thép) và các phụ lục. Phần nào kết luận mà không có số liệu hoặc phụ lục đỡ thì cần hỏi lại.

## 2. Cách tính qua ví dụ
Cường độ bê tông hiện trường từ mẫu khoan (ví dụ riêng để học, không phải số liệu bài nộp):
- Mẫu khoan đường kính 62 mm có diện tích chịu lực = pi x 62 x 62 / 4 = 3019 mm2.
- Lực phá hoại 64,0 kN, hệ số chuyển đổi 1,10.
- Cường độ mẫu khoan = 64,0 x 1000 / 3019 = 21,2 MPa.
- Rht = 21,2 x 1,10 = 23,3 MPa. So với yêu cầu (ví dụ 20,25 MPa) thì đạt.
Tính bằng số chưa làm tròn, chỉ làm tròn khi trình bày.

Diện tích cốt thép: một thanh D18 có diện tích pi x 18 x 18 / 400 = 2,545 cm2; 5 thanh D18 = 12,72 cm2; 2 thanh D18 = 5,09 cm2. So thép thực tế với thép thiết kế để biết thiếu bao nhiêu phần trăm, rồi đối chiếu với thép yêu cầu trong bảng kiểm tính.

Độ võng: so độ võng lớn nhất tính toán với độ võng cho phép của nhịp (ví dụ nhịp L thì cho phép L/200).

## 3. Những chỗ AI hay sai, người kiểm định phải tự kiểm tra
1. Đọc kết luận mà bỏ qua phụ lục: kết luận ở mục này có thể khác với kết quả ở mục khác.
2. Số liệu lặp lại ở nhiều nơi (tải trọng, tên công trình, địa danh, ngày tháng) có thể không khớp nhau; AI dễ lấy một chỗ rồi coi là đúng.
3. Mục lục và số mục: AI có thể không phát hiện mục lục lệch với nội dung.
4. Ngày tháng, số hiệu văn bản pháp lý: AI dễ tự sửa cho "hợp lý" hoặc tự bịa số hiệu.
5. Tiêu chuẩn còn hiệu lực hay đã thay thế: không tin AI, phải hỏi chuyên gia hoặc tra nguồn chính thức.
6. Chỗ để trống trong báo cáo: AI dễ tự điền số cho đủ. Yêu cầu AI ghi [chưa rõ].
7. File scan, ảnh, bản vẽ: AI đọc sai chữ nhỏ và số trong bảng; luôn đối chiếu với ảnh gốc.

Mẫu giao việc cho hồ sơ kiểm định:
```
Tôi là [vai trò] tại [đơn vị]. Tôi cần [rà soát / tóm tắt / lập] [loại hồ sơ].
Dữ liệu tôi đính kèm là [tên file]. Hãy so sánh chéo giữa các file và các mục.
Ghi rõ vị trí (file, mục, trang) của từng phát hiện. Chỗ nào thiếu thông tin thì ghi [chưa rõ], không tự bịa.
```

## 4. Thực hành

### Thực hành 1 – Cho AI rà soát hồ sơ (Câu 3)
Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b8-prompt/#cau3 , tải 3 file (Báo cáo V1, Phiếu thí nghiệm, Phụ lục kiểm tính) rồi gửi kèm prompt. Chụp màn hình phần AI trả lời. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Mình gửi kèm 3 file của một bộ hồ sơ kiểm định chất lượng công trình (dữ liệu mẫu): Báo cáo kiểm định bản V1, Phiếu kết quả thí nghiệm nén mẫu bê tông, và Phụ lục kiểm tính kết cấu. Bạn đóng vai chuyên viên rà soát hồ sơ.
1. Tóm tắt báo cáo trong 5 dòng: công trình, hạng mục kiểm định, kết quả cường độ bê tông, kết quả kiểm tra thép và khả năng chịu lực, kết luận.
2. Rà soát và lập bảng các chỗ không nhất quán, sai sót hoặc còn thiếu. Mỗi dòng gồm: số thứ tự, vị trí (tên file, mục, trang), nội dung phát hiện, mức độ nghiêm trọng (cao, trung bình, thấp). Hãy so sánh chéo giữa các file và giữa các mục trong cùng một file (mục lục với nội dung, số liệu lặp lại ở nhiều nơi, ngày tháng, địa danh, tên công trình, chỗ để trống).
3. Với mỗi chỗ nghi ngờ, ghi rõ cần hỏi lại ai (đơn vị lập báo cáo, phòng thí nghiệm hay thiết kế) và hỏi câu gì.
4. Về tiêu chuẩn, quy chuẩn còn hiệu lực hay đã thay thế: chỉ đưa ra câu hỏi để chuyên gia xác nhận, không tự khẳng định.
Chỗ nào không thấy trong file thì ghi [không có trong file], tuyệt đối không tự bịa số liệu hay số hiệu văn bản.
Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

### Thực hành 2 – App Kiểm tra nhanh kết quả kiểm định (Câu 4)
Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b8-prompt/#cau4 . Bấm Copy, dán vào AI, trả lời 2 câu AI hỏi, thử đúng các ví dụ AI nêu, lấy link chia sẻ app. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Hãy tạo cho mình một app "Kiểm tra nhanh kết quả kiểm định" cho kỹ sư kiểm định xây dựng, chạy trong 1 file HTML, gồm 2 tab.
1. Mở đầu, hỏi mình 2 điều: tên của mình, và tên app mình thích (hãy gợi ý 3 tên để mình chọn). DỪNG chờ mình trả lời.
2. Tab 1 "Cường độ bê tông mẫu khoan". Ô nhập: Đường kính mẫu khoan (mm, mặc định 62), Lực phá hoại (kN), Hệ số chuyển đổi, Yêu cầu Rht tối thiểu (MPa, mặc định 20,25), Yêu cầu từng mẫu tối thiểu (MPa, mặc định 16,875). Cho nhập nhiều mẫu (thêm hàng).
   App tự tính và hiện cho từng mẫu: Diện tích chịu lực (mm2) = pi x đường kính x đường kính / 4; Cường độ mẫu khoan (MPa) = Lực phá hoại (kN) x 1000 / diện tích; Cường độ hiện trường Rht (MPa) = cường độ mẫu khoan x hệ số chuyển đổi; Kết quả Đạt hoặc Không đạt khi so với yêu cầu. Làm tròn 1 chữ số thập phân khi hiện, nhưng tính bằng số chưa làm tròn.
3. Tab 2 "Diện tích cốt thép". Ô nhập: Số thanh và Đường kính (mm) cho phương án theo thiết kế và phương án thực tế. App tính và hiện diện tích thép (cm2) = số thanh x pi x đường kính x đường kính / 400, hiệu số, và phần trăm thực tế so với thiết kế.
4. Cảnh báo màu đỏ bằng tiếng Việt khi nhập thiếu, số âm, hoặc đường kính bằng 0.
5. Tự kiểm tra trước khi đưa mình: với mẫu đường kính 62, lực 67,55 kN, hệ số 1,121 thì phải ra cường độ mẫu 22,4 MPa và Rht 25,1 MPa; mẫu lực 64,78 kN, hệ số 1,116 thì Rht 23,9 MPa. Thép thiết kế 5 thanh D18 phải ra 12,72 cm2; thực tế 2 thanh D18 ra 5,09 cm2, tức 40% so với thiết kế. Nếu app ra khác thì sửa rồi mới đưa mình.
6. Lấy logo IATC từ website https://iatcvn.com, đặt ở đầu app. Màu IATC: nền navy #0B1F3A, nhấn cam #FF6B1A, xanh lá #00D68F. Bố cục dễ đọc trên điện thoại.
7. Ghi dòng nhỏ: "Kết quả chỉ để tham khảo, kỹ sư kiểm định phải đối chiếu tiêu chuẩn hiện hành và hồ sơ thí nghiệm trước khi ký."
8. Cuối cùng, hướng dẫn mình lấy một đường link để chia sẻ app, vì mình sẽ nộp bài bằng link.
Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

### Thực hành 3 – Soạn báo cáo kiểm định thu gọn (Câu 5)
Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b8-prompt/#cau5 , tải Báo cáo V1 làm mẫu bố cục, gửi kèm prompt. Hãy tự tính trước ra giấy cường độ và Rht của 3 mẫu để đối chiếu với AI. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Bạn đóng vai kỹ sư kiểm định xây dựng. Hãy soạn Báo cáo kiểm định chất lượng công trình thu gọn (1 đến 2 trang A4) với dữ liệu giả định sau. Tham khảo bố cục báo cáo mẫu mình đính kèm (file Báo cáo kiểm định bản V1), nhưng KHÔNG dùng tên, địa chỉ, số liệu hay tên người của báo cáo mẫu.
- Công trình: Nhà xưởng sản xuất Mẫu Việt (giả định). Hạng mục: dầm, sàn tầng 2. Địa điểm: [chưa rõ]. Chủ đầu tư: Công ty TNHH Mẫu Việt (giả định). Đơn vị kiểm định: Công ty Mẫu Kiểm Định (giả định).
- Cấp độ bền thiết kế: B20. Yêu cầu theo báo cáo mẫu: Rht tối thiểu 20,25 MPa và từng mẫu tối thiểu 16,875 MPa.
- 3 mẫu khoan: đường kính 62 mm (diện tích 3019 mm2), lực phá hoại lần lượt 70,2 kN; 66,3 kN; 75,0 kN, hệ số chuyển đổi lần lượt 1,12; 1,11; 1,04.
- Hiện trạng: kết cấu sử dụng bình thường, có 1 ô sàn nhịp lớn rung nhẹ khi đi lại.
Yêu cầu:
1. Tự tính cho từng mẫu: cường độ mẫu khoan = lực x 1000 / 3019 và Rht = cường độ mẫu khoan x hệ số chuyển đổi. Ghi từng phép tính ra để mình kiểm tra, rồi so với yêu cầu và kết luận Đạt hoặc Không đạt.
2. Báo cáo có các mục: Thông tin chung; Đối tượng và nội dung kiểm định; Kết quả hiện trạng; Kết quả cường độ bê tông (dạng bảng); Kết luận; Kiến nghị. Kết luận phải khớp với số liệu trong bảng và phần hiện trạng, không được mâu thuẫn.
3. Chỗ nào thiếu thông tin thì ghi [chưa rõ], tuyệt đối không tự bịa, không dùng thông tin thật.
4. Gửi mình bản nháp để duyệt. Khi mình nhắn OK, xuất file PDF để mình nộp bài.
Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

Gợi ý Tổ Trợ lý: một AI soạn báo cáo, AI thứ hai tính lại số liệu độc lập và rà mâu thuẫn, Claude đối chiếu và báo chỗ lệch.

## 5. Nộp bài
Google Form Bài 8 có 5 câu: Câu 1 trắc nghiệm, Câu 2 tự luận, Câu 3 gửi ảnh chụp màn hình, Câu 4 gửi link app, Câu 5 gửi file PDF báo cáo kiểm định thu gọn; cuối Form có 1 câu khảo sát không tính điểm. Mỗi câu nộp bằng link hoặc ảnh theo yêu cầu, không nộp cả hai.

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
