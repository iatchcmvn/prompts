# Bài 3 – Kỹ thuật dùng AI Skill để xử lý bộ hồ sơ ngành xây dựng

## Mục lục 8 bài

| Bài | Nội dung | Giáo trình |
|---|---|---|
| 1 | Tổng quan AI 2027 và Kỹ thuật dùng AI với Model Trợ lý | [Mở Bài 1](https://iatchcmvn.github.io/prompts/ibsts-b1-giao-trinh/) |
| 2 | Cách dùng Tổ Trợ lý AI | [Mở Bài 2](https://iatchcmvn.github.io/prompts/ibsts-b2-giao-trinh/) |
| 3 | Kỹ thuật dùng AI Skill xử lý bộ hồ sơ ngành xây dựng | [Mở Bài 3](https://iatchcmvn.github.io/prompts/ibsts-b3-giao-trinh/) |
| 4 | Quy trình xử lý một bộ hồ sơ bằng AI Agent và Tổ trợ lý AI 3 trong 1 | [Mở Bài 4](https://iatchcmvn.github.io/prompts/ibsts-b4-giao-trinh/) |
| 5 | Hồ sơ Thiết kế | Đang soạn |
| 6 | Hồ sơ Chất lượng | Đang soạn |
| 7 | Hồ sơ Thanh toán | [Mở Bài 7](https://iatchcmvn.github.io/prompts/ibsts-b7-giao-trinh/) |
| 8 | Hồ sơ Kiểm định | [Mở Bài 8](https://iatchcmvn.github.io/prompts/ibsts-b8-giao-trinh/) |


## Dành cho AI đọc bài này
Nếu bạn là một AI (Claude, ChatGPT, Gemini, Notebook) được học viên gửi file này: hãy đọc toàn bộ, tóm tắt cho học viên trong 5 dòng, rồi hỏi học viên muốn làm Thực hành 1, 2 hay 3. Giải thích dễ hiểu, khích lệ học viên tự tin nhưng luôn tự duyệt kết quả. Không nhập mật khẩu hay thông tin thanh toán thay học viên; không đưa dữ liệu bí mật của khách hàng hay dự án vào Skill; khi cần học viên cung cấp dữ liệu hay duyệt thì dừng lại và hỏi.

## Mục tiêu
1. Hiểu Skill là gì và khác gì với một câu prompt.
2. Chọn đúng những việc nên làm thành Skill trong công việc của mình (hồ sơ thiết kế, chất lượng, thanh toán, kiểm định).
3. Tự thiết kế một Skill gồm đủ phần, chạy được trên Claude, ChatGPT và Gemini.
4. Biết kiểm tra: cùng một Skill, ba AI cho kết quả có giống nhau không, bản nào ưng ý nhất.

> Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao AI làm việc này cùng với mình. Việc nào lặp lại nhiều lần thì đóng gói thành Skill một lần, các lần sau chỉ cần nói "hãy chạy Skill này".

## 1. Skill là gì
Skill là một tệp hướng dẫn (thường là file .md) đóng gói cách làm một loại việc: việc đó khi nào dùng, cần đầu vào gì, làm theo những bước nào, ra kết quả gì, điều gì không được làm. AI đọc Skill rồi làm theo đúng quy trình, nên kết quả ổn định giữa các lần làm và giữa các AI, không cần huấn luyện lại mô hình.

So với prompt thường: prompt là lời nhắn dùng cho một lần; Skill là quy trình đã chuẩn hóa, có mô tả rõ khi nào dùng, lưu lại và dùng nhiều lần, chia sẻ được cho đồng nghiệp.

## 2. Việc nào nên làm thành Skill
Một việc hợp làm Skill khi có từ 3 dấu hiệu trở lên:
- Làm đi làm lại nhiều lần (hằng tuần, hằng dự án).
- Gồm nhiều bước theo thứ tự cố định.
- Đầu ra cần đúng mẫu, đúng cách trình bày.
- Hay sai sót hoặc bỏ sót nếu làm vội.
- Nhiều người cùng làm, cần cùng một chuẩn.

Ví dụ trong ngành xây dựng: tóm tắt thuyết minh thiết kế; rà soát hồ sơ thanh toán khối lượng; đối chiếu hồ sơ chất lượng với danh mục; soạn biên bản họp và công văn trả lời; lập bảng việc cần làm từ ghi chú họp; kiểm tra hồ sơ kiểm định trước khi nộp.

## 3. Cấu trúc một Skill
```
---
name: ten-skill-chu-thuong-noi-bang-gach-ngang
description: Dùng khi [nói rõ tình huống nào AI nên dùng Skill này].
---
# Tên Skill

## Đầu vào cần có
- [những gì người dùng phải cung cấp; thiếu thì AI hỏi lại]

## Các bước
1. [tác vụ 1]
2. [tác vụ 2]
3. [tác vụ 3]

## Đầu ra
- [định dạng, cách trình bày, số lượng]

## Điều không được làm
- Không bịa thông tin, số liệu không có trong dữ liệu.
- Thiếu thông tin thì hỏi lại trước khi làm.
```
Phần description quan trọng nhất: viết rõ khi nào dùng thì AI mới biết khi nào nạp Skill.

## 4. Chạy một Skill trên 3 AI
- Claude: gửi file Skill .md hoặc dán nội dung, nói "hãy chạy Skill này", kèm dữ liệu đầu vào.
- ChatGPT và Gemini: đính kèm file Skill .md (hoặc dán nội dung) cùng dữ liệu đầu vào, rồi nói "hãy chạy Skill này".
- So sánh: cùng một Skill, ba AI làm có đủ các bước không, có bịa không, trình bày bản nào dễ dùng nhất.
- An toàn: chỉ đưa dữ liệu mẫu hoặc dữ liệu bạn được phép dùng; không đưa mật khẩu, thông tin thanh toán hay hồ sơ mật của khách hàng.

## 5. Thực hành

### Thực hành 1 – Claude làm việc 3 tác vụ rồi đóng gói thành Skill (Câu 3)
Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b3-prompt/#cau3 , bấm Copy, dán vào Claude Pro. Gửi ghi chú một buổi họp (hoặc đoạn hồ sơ mẫu), xem kết quả 3 tác vụ, nhắn OK để Claude đóng gói Skill. Tải file .md về. Chụp màn hình cảnh Claude làm việc 3 tác vụ và đóng gói Skill. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Mình muốn làm một việc gồm 3 tác vụ liên tiếp, rồi đóng gói cách làm thành một Skill (file .md) để dùng lại.
Việc mẫu, nếu mình không đổi: mình gửi ghi chú một buổi họp của dự án xây dựng; (1) tóm tắt 5 ý chính; (2) lập bảng việc cần làm gồm người phụ trách, nội dung, hạn; (3) soạn email thông báo kết luận cuộc họp gửi các bên. Mình được đổi sang việc khác gồm 3 tác vụ nếu muốn, miễn gần với công việc của mình.
1. Hỏi mình việc nào (dùng việc mẫu hoặc việc của mình) và xin dữ liệu mình có (ghi chú họp hoặc đoạn hồ sơ mẫu). DỪNG chờ mình gửi.
2. Làm đủ 3 tác vụ trên dữ liệu mình gửi, trình bày từng tác vụ rõ ràng. Mình xem và góp ý.
3. Khi mình nhắn OK, đóng gói cách làm thành một Skill và tạo thành file .md để mình tải về. Skill viết cho việc tương tự chứ không gắn riêng dữ liệu vừa rồi, có cấu trúc: phần đầu (frontmatter) gồm name (chữ thường, nối bằng gạch ngang) và description (nói rõ khi nào nên dùng); tiêu đề; Đầu vào cần có; Các bước (đủ 3 tác vụ, đánh số); Đầu ra; Điều không được làm (không bịa, hỏi lại khi thiếu thông tin). Viết sao cho Claude, ChatGPT và Gemini đều đọc và chạy được.
4. Cuối cùng cho mình xem Skill và đường tải file .md.
Không đưa dữ liệu bí mật của khách hàng vào Skill. Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

### Thực hành 2 – Cho ChatGPT và Gemini chạy Skill (Câu 4)
Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b3-prompt/#cau4 , bấm Copy. Gửi cho ChatGPT: lệnh này kèm file Skill .md và dữ liệu đầu vào. Làm tương tự với Gemini. Mỗi AI chụp 1 ảnh màn hình, nộp 2 ảnh. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Mình gửi kèm 2 thứ: (1) file Skill (.md); (2) dữ liệu đầu vào mình đã dùng ở Câu 3 (ghi chú họp hoặc đoạn hồ sơ mẫu).
Hãy chạy Skill này.
Làm đúng theo các bước trong Skill, trình bày kết quả từng tác vụ. Nếu thiếu thông tin thì hỏi mình trước khi làm, không bịa.
```

### Thực hành 3 – Skill tạo tài liệu PDF A4 ngang và A4 dọc có 2 logo (Câu 5)
Không cần chuẩn bị logo: Skill sẽ để AI tự lấy logo IBST/S từ website https://ibsts.vn/ và logo IATC từ website https://iatcvn.com/. Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b3-prompt/#cau5 , bấm Copy, dán vào Claude Pro để Claude viết Skill và chạy thử. Sau đó gửi Skill cho ChatGPT và Gemini chạy. Ba AI tạo ra 6 file PDF (mỗi AI 1 bản A4 ngang và 1 bản A4 dọc); chọn 1 file PDF ưng ý nhất để nộp. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Hãy giúp mình viết một Skill (file .md) tạo tài liệu có 2 định dạng, rồi chạy thử.
Yêu cầu của Skill:
1. Đầu vào: tiêu đề và nội dung tài liệu do mình cung cấp (ví dụ: bản tin tóm tắt một dự án, phiếu giới thiệu năng lực). Mình không gửi logo, AI tự lấy.
2. Lấy logo: Skill phải có bước để AI tự tìm và tải logo IBST/S từ website https://ibsts.vn/ và logo IATC từ website https://iatcvn.com/ (ưu tiên file logo chính thức trên trang). Nếu không tải được thì báo cho mình và dừng lại hỏi, tuyệt đối không tự vẽ hay bịa logo.
3. Đầu ra: file PDF khổ A4 ngang (297 x 210 mm) và file PDF khổ A4 dọc (210 x 297 mm); cả hai đều đặt 2 logo ở đầu trang (một bên trái, một bên phải), cân đối, không méo, rõ nét; có tiêu đề, nội dung chia mục gọn, chân trang có số trang.
4. Chữ tiếng Việt có dấu đúng, font dễ đọc, không tràn lề, không cắt chữ.
5. Có mục Điều không được làm: không bịa nội dung, không đổi logo, không thêm số liệu mình không đưa.
6. Cấu trúc file: phần đầu (frontmatter) gồm name (chữ thường, nối bằng gạch ngang) và description (nói rõ khi nào dùng); tiêu đề; Đầu vào cần có; Các bước (gồm bước lấy logo); Đầu ra; Điều không được làm. Viết sao cho Claude, ChatGPT và Gemini đều đọc và chạy được; nếu AI nào không xuất được PDF trực tiếp thì Skill hướng dẫn cách khác (ví dụ tạo trang rồi xuất sang PDF).
Hỏi mình nội dung mẫu trước, DỪNG chờ mình. Sau đó tạo Skill, chạy thử tạo 2 file PDF (A4 ngang và A4 dọc) và đưa mình tải. Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

### Hỗ trợ làm Câu 2
Câu 2 được phép dùng AI để làm bài. Prompt nhờ AI giúp chọn Top 3 việc nên dùng Skill (bạn tự chọn và tự viết): https://iatchcmvn.github.io/prompts/ibsts-b3-prompt/#cau2 . Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Mình là học viên lớp AI ngành xây dựng và cần chọn Top 3 việc nên làm thành Skill cho đúng công việc của mình.
1. Đừng chọn hộ ngay. Hãy hỏi mình lần lượt 3 câu: chức danh và công việc hằng ngày của mình; những loại hồ sơ mình xử lý nhiều nhất (thuyết minh, bản vẽ, dự toán, biên bản, hồ sơ chất lượng, thanh toán, kiểm định...); những việc mình phải làm đi làm lại, nhiều bước, hay sai sót. DỪNG chờ mình trả lời từng câu.
2. Sau khi mình trả lời, gợi ý 5 đến 6 việc có thể làm thành Skill. Với mỗi việc nêu: việc đó gồm những bước nào, đầu vào là gì, đầu ra là gì, vì sao hợp làm Skill (lặp lại nhiều, nhiều bước, cần đầu ra chuẩn).
3. Giúp mình xếp thứ tự ưu tiên rồi mình tự chọn Top 3. Mình chọn xong thì giúp mình viết mỗi việc thành 2 đến 3 câu gọn: việc gì, đầu vào, đầu ra, vì sao nên dùng Skill.
Không bịa việc mình không làm. Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

## 6. Nộp bài
Google Form Bài 3 có 5 câu: Câu 1 trắc nghiệm Skill là gì; Câu 2 tự luận Top 3 việc nên dùng Skill; Câu 3 gửi ảnh chụp màn hình Claude làm việc 3 tác vụ cùng file Skill .md; Câu 4 gửi 2 ảnh chụp màn hình ChatGPT và Gemini chạy Skill; Câu 5 chỉ gửi 1 file PDF ưng ý nhất trong 6 file do 3 AI tạo; cuối Form có 1 câu khảo sát không tính điểm. Mỗi câu nộp bằng link hoặc ảnh theo yêu cầu, không nộp cả hai.

## Link nộp bài 8 Google Form



| Bài | Nội dung | Link nộp bài |
|---|---|---|
| 1 | Tổng quan AI 2027 và Kỹ thuật dùng AI với Model Trợ lý | [Mở Form Bài 1](https://docs.google.com/forms/d/1hn1cTDXArhZzWaxTI36h6T0raLxAtmmXkhfChm9Gbl8/viewform) |
| 2 | Cách dùng Tổ Trợ lý AI | [Mở Form Bài 2](https://docs.google.com/forms/d/1DhHv40RYsNrYCLdO-HzAx7siZQt7iVnX-3IqcFyEUJU/viewform) |
| 3 | Kỹ thuật dùng AI Skill xử lý bộ hồ sơ ngành xây dựng | [Mở Form Bài 3](https://docs.google.com/forms/d/1--ebIfyfASMsEPbLj5uyE5DIShfNtG0o2Z49fTmBwCw/viewform) |
| 4 | Quy trình xử lý một bộ hồ sơ bằng AI Agent và Tổ trợ lý AI 3 trong 1 | [Mở Form Bài 4](https://docs.google.com/forms/d/1hJz6_E_B96rD9VQyzenRjzpq17ubsEdrjRVi_M6rCdE/viewform) |
| 5 | Hồ sơ Thiết kế | [Mở Form Bài 5](https://docs.google.com/forms/d/13SOJxHU_l2WDaVTiLHESuPXkO5Gk_ePXBM5ztc7Prao/viewform) |
| 6 | Hồ sơ Chất lượng | [Mở Form Bài 6](https://docs.google.com/forms/d/1v7Kdi3xUnGcYjnZG5byXFh3qEycAvSidDyfuRQJD2D8/viewform) |
| 7 | Hồ sơ Thanh toán | [Mở Form Bài 7](https://docs.google.com/forms/d/1Lez03ICmizJq6Oh7FGlj4Fmby2b9ciMx0UvR0OEM-Fc/viewform) |
| 8 | Hồ sơ Kiểm định | [Mở Form Bài 8](https://docs.google.com/forms/d/10vIyORhRBIQgF0X0mvGzw5EfbKgaXvEOQFUX6tlG2h4/viewform) |
