# Bài 4 – Quy trình xử lý một bộ hồ sơ bằng AI Agent và Tổ trợ lý AI 3 trong 1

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
Nếu bạn là một AI (Claude, ChatGPT, Gemini, Notebook) được học viên gửi file này: hãy đọc toàn bộ, tóm tắt cho học viên trong 5 dòng, rồi hỏi học viên muốn làm Thực hành 1, 2 hay 3. Giải thích dễ hiểu, khích lệ học viên tự tin nhưng luôn tự duyệt kết quả. Không nhập mật khẩu hay thông tin thanh toán thay học viên; không đưa dữ liệu bí mật của khách hàng hay dự án vào cuộc trò chuyện; khi cần học viên cung cấp dữ liệu hay duyệt thì dừng lại và hỏi.

## Mục tiêu
1. Biết lưu hồ sơ ở đâu để cả Tổ trợ lý AI cùng đọc được.
2. Hiểu AI Agent và Tổ trợ lý AI 3 trong 1 (Claude, ChatGPT, Gemini) phối hợp như thế nào.
3. Vẽ được quy trình xử lý một bộ hồ sơ của mình thành 5 bước chính.
4. Đề xuất quy trình mới có AI hỗ trợ ở 3 cấp độ: Ít, Trung bình, Nhiều, rồi giao AI vẽ lại thành sơ đồ.

> Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao AI làm việc này cùng với mình. Mình lo việc quyết định và duyệt; AI lo việc đọc, soạn, đối chiếu, vẽ.

## 1. Hồ sơ nên lưu ở đâu để cả Tổ trợ lý AI đều đọc được
Lưu hồ sơ trên Google Drive. Hồ sơ nằm trong một máy tính thì chỉ máy đó đọc được; giao cho một AI giữ riêng thì các AI còn lại không thấy. Trên Google Drive, một thư mục dùng chung cho cả Claude, ChatGPT và Gemini kết nối vào đọc, bạn lại kiểm soát được ai được xem, ai được sửa, và luôn có một bản gốc duy nhất.

Cách làm gọn: mỗi dự án một thư mục, trong đó mỗi bộ hồ sơ một thư mục con (ví dụ: 01-Thiet-ke, 02-Chat-luong, 03-Thanh-toan, 04-Kiem-dinh). Đặt tên file có ngày và phiên bản. Chỉ chia sẻ cho người và AI cần dùng; hồ sơ mật thì chỉ dùng bản đã được phép.

## 2. AI Agent và Tổ trợ lý AI 3 trong 1
AI Agent là AI không chỉ trả lời mà còn tự làm một chuỗi việc: mở hồ sơ, đọc, đối chiếu, soạn kết quả, rồi báo cáo lại cho bạn. Bạn giao mục tiêu, Agent tự chia việc và làm từng bước.

Tổ trợ lý AI 3 trong 1 là ba AI phối hợp như một tổ: Claude làm Tổ trưởng nhận việc từ bạn, chia việc; ChatGPT và Gemini nhận phần việc phù hợp thế mạnh của từng bên; Tổ trưởng kiểm tra, tổng hợp và báo cáo lại cho bạn. Bạn không phải mở từng AI để giao việc từng lần. Điều kiện: hồ sơ phải nằm ở nơi cả ba đọc được (mục 1).

## 3. Ba cấp độ dùng AI trong một quy trình
| Cấp độ | AI làm gì | Người làm gì | Khi nào hợp |
|---|---|---|---|
| Ít | Hỗ trợ vài bước đơn giản: tóm tắt, soát lỗi chính tả, soạn nháp | Làm chính, tự làm các bước còn lại | Hồ sơ nhạy cảm, mới làm quen AI |
| Trung bình | Làm nháp phần lớn các bước | Duyệt và sửa từng bước | Hồ sơ thông thường, cần nhanh hơn |
| Nhiều | Tổ trợ lý AI 3 trong 1 làm gần hết, tự đối chiếu chéo | Giao việc, duyệt kết quả cuối | Hồ sơ lặp lại nhiều, quy trình đã ổn định |

Dù ở cấp độ nào, người luôn là người chịu trách nhiệm cuối cùng: kiểm tra số liệu, căn cứ, chữ ký trước khi dùng.

## 4. Ví dụ quy trình 5 bước chính (chỉ để tham khảo)
1. Tiếp nhận và lưu hồ sơ lên Google Drive đúng thư mục.
2. Rà soát: đối chiếu với danh mục, yêu cầu, hợp đồng.
3. Xử lý: lập, tính, soạn nội dung chính của bộ hồ sơ.
4. Kiểm tra và duyệt: soát lỗi, người có thẩm quyền duyệt.
5. Hoàn thiện, gửi và lưu trữ.
Bộ hồ sơ của bạn có thể khác. Hãy vẽ theo cách bạn thực sự đang làm, gom thành đúng 5 bước chính.

## 5. Thực hành

### Thực hành 1 – Vẽ quy trình 5 bước xử lý bộ hồ sơ đầu tiên (Câu 3)
Chọn bộ hồ sơ đầu tiên trong Top 4 ở Câu 2. Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b4-prompt/#cau3 , bấm Copy, dán vào Claude, trả lời các câu hỏi, duyệt 5 bước rồi nhắn OK để Claude vẽ sơ đồ. Chụp màn hình sơ đồ để nộp. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Mình muốn vẽ quy trình xử lý một bộ hồ sơ trong công việc của mình thành sơ đồ đúng 5 bước chính.
1. Hỏi mình lần lượt: (a) bộ hồ sơ nào (loại hồ sơ đầu tiên trong Top 4 của mình); (b) hiện nay mình xử lý bộ hồ sơ này qua những việc nào, theo thứ tự nào, ai làm, dùng công cụ gì; (c) khâu nào hay chậm hoặc hay sai sót. DỪNG chờ mình trả lời từng câu.
2. Gom lại thành đúng 5 bước chính (không hơn không kém), mỗi bước có tên ngắn và một dòng mô tả: ai làm, đầu vào, đầu ra. Gửi mình xem, DỪNG chờ mình nhắn OK hoặc góp ý.
3. Khi mình nhắn OK, vẽ thành sơ đồ quy trình: 5 hộp nối nhau bằng mũi tên theo thứ tự, đánh số 1 đến 5, tên bước rõ ràng, chữ tiếng Việt có dấu đúng, không tràn khung, màu nhã nhặn, có tiêu đề ghi tên bộ hồ sơ. Hiển thị sơ đồ ngay trong cuộc trò chuyện (ví dụ bằng Artifact) để mình chụp màn hình.
Không bịa bước mình không làm. Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

### Thực hành 2 – Đề xuất quy trình có AI ở 3 cấp độ và xuất PDF (Câu 4)
Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b4-prompt/#cau4 , bấm Copy, dán vào Claude và gửi kèm quy trình 5 bước của bạn. Duyệt đề xuất, nhắn OK để Claude xuất file PDF mô tả chi tiết. Nộp file PDF. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Mình gửi kèm quy trình 5 bước xử lý bộ hồ sơ của mình (ảnh sơ đồ ở Câu 3 hoặc mô tả bằng chữ). Hãy giúp mình tạo quy trình mới có AI hỗ trợ ở 3 cấp độ.
Ba cấp độ: ÍT = AI chỉ hỗ trợ vài bước đơn giản (tóm tắt, soát lỗi, soạn nháp), người làm là chính; TRUNG BÌNH = AI làm nháp phần lớn các bước, người duyệt từng bước; NHIỀU = Tổ trợ lý AI 3 trong 1 (Claude, ChatGPT, Gemini) làm gần hết, hồ sơ lưu trên Google Drive để cả ba cùng đọc, người chỉ giao việc và duyệt kết quả cuối.
1. Với mỗi cấp độ, đi qua đủ 5 bước của mình và nêu: AI làm gì, AI nào làm (Claude, ChatGPT hay Gemini), người làm gì và duyệt ở đâu, đầu vào, đầu ra, rủi ro cần kiểm tra.
2. Gợi ý nên chọn cấp độ nào cho loại hồ sơ này, theo mức độ quan trọng và độ nhạy cảm của hồ sơ.
3. Hỏi mình cần sửa gì, DỪNG chờ mình nhắn OK.
4. Khi mình nhắn OK, xuất file PDF khổ A4 mô tả chi tiết: tiêu đề, bảng 5 bước x 3 cấp độ, giải thích từng cấp độ, lưu ý an toàn. Mô tả đủ rõ để một AI khác chỉ cần đọc PDF là vẽ được sơ đồ. Chữ tiếng Việt có dấu đúng, không tràn lề. Cho mình đường tải file PDF.
Không bịa chức năng AI không có. Không đưa dữ liệu bí mật của khách hàng vào. Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

### Thực hành 3 – Giao ChatGPT vẽ sơ đồ, xuất PNG và SVG (Câu 5)
Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b4-prompt/#cau5 , bấm Copy, dán vào Claude Pro và gửi kèm file PDF Câu 4. Claude giao ChatGPT vẽ theo PDF, kiểm tra rồi đưa bạn 2 file ảnh PNG và SVG của cùng một sơ đồ. Nộp cả 2 file. Nếu Claude chưa điều khiển được trình duyệt trên máy bạn, hãy tự gửi PDF và lệnh vẽ cho ChatGPT rồi yêu cầu xuất PNG và SVG. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Mình gửi kèm file PDF mô tả quy trình có AI ở 3 cấp độ (Câu 4). Hãy làm Tổ trưởng: giao ChatGPT vẽ sơ đồ theo mô tả trong PDF, còn bạn kiểm tra kết quả.
1. Đọc PDF rồi soạn một lệnh vẽ rõ ràng cho ChatGPT: một sơ đồ gồm 3 làn ngang (ÍT, TRUNG BÌNH, NHIỀU), mỗi làn có 5 bước nối nhau bằng mũi tên; bước do AI làm khác màu với bước do người làm, có chú giải; chữ tiếng Việt có dấu đúng, không tràn khung; đúng nội dung PDF, không thêm bớt.
2. Mở ChatGPT trên trình duyệt (mình đã đăng nhập sẵn), gửi file PDF và lệnh trên. Yêu cầu ChatGPT xuất 2 file của cùng một sơ đồ: ảnh PNG và ảnh SVG. Nếu không xuất trực tiếp được thì viết mã SVG rồi dùng Python chuyển sang PNG.
3. Kiểm tra: đủ 3 làn x 5 bước, chữ đúng và đọc rõ. Nếu sai thì yêu cầu ChatGPT sửa, tối đa 2 lần.
4. Tải 2 file về và đưa mình xem trước khi nộp.
Nếu ChatGPT hay trang web yêu cầu đăng nhập, mật khẩu hoặc thanh toán thì dừng lại báo mình, không tự nhập. Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

## 6. Nộp bài
Google Form Bài 4 có 5 câu: Câu 1 trắc nghiệm nơi lưu hồ sơ để cả Tổ trợ lý AI đọc được; Câu 2 tự luận Top 4 loại hồ sơ bạn xử lý thường xuyên (mỗi loại một dòng); Câu 3 gửi ảnh chụp màn hình sơ đồ quy trình 5 bước; Câu 4 gửi file PDF mô tả quy trình có AI ở 3 cấp độ; Câu 5 gửi 2 file ảnh PNG và SVG do ChatGPT vẽ; cuối Form có 1 câu khảo sát không tính điểm. Mỗi câu nộp bằng link hoặc ảnh/tệp theo yêu cầu, không nộp cả hai.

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
