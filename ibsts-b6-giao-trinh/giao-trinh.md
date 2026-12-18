# Bài 6 – Hồ sơ Chất lượng: xử lý hồ sơ thực tế bằng AI, rồi gộp thành Skill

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
2. Ghép các kết quả thành sản phẩm cuối của bộ hồ sơ: Biên bản nghiệm thu khối lượng hoàn thành.
3. Biết đóng gói cả 4 tác vụ thành một Skill để chạy một lượt và dùng lại nhiều lần cho công việc lặp đi lặp lại.

> Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao AI làm việc này cùng với mình. Mình lo việc quyết định và duyệt; AI lo việc đọc, trích, đối chiếu, soạn.

## 1. Cách học của bài này
Học viên làm 4 tác vụ xử lý file đơn lẻ, mỗi tác vụ một file thực tế trong bộ hồ sơ anh Thịnh gửi. Câu 4 ghép kết quả thành Biên bản nghiệm thu khối lượng hoàn thành kèm phụ lục. Câu 5 đóng gói cả 4 tác vụ thành một Skill chạy một lượt.

Trước đây bạn dùng AI 4 lần đơn lẻ để ra kết quả cuối. Sau bài này bạn có một Skill chạy một lượt cả 4 tác vụ. Lần sau gặp bộ hồ sơ tương tự, chỉ cần gửi file và giao Skill làm.

## 2. Tài liệu thực hành (bộ hồ sơ mẫu của anh Thịnh, IBST/S)
Thư mục gốc: https://drive.google.com/drive/folders/1XAoqXlSG4V3d6k-bayEqF2DJ87BBXioH
- File nghiệm thu vật liệu 1.2 BBNT VLDV (Câu 1): https://drive.google.com/file/d/1DX_XUXx0rd8pjv-ZvP0txdW_oCIhMIQ-/view
- File nghiệm thu công việc 1.1 BBNT CVXD (Câu 2): https://drive.google.com/file/d/1F2L-BsAAh8Oa01rJDP6aznwVgtYIYi3L/view
- File quyết toán Mau-03c A-B, Excel (Câu 3): https://drive.google.com/file/d/1Y-dfPGzsMdmCoTYPtDYcTcKNii5woGTF/view
- Biên bản nghiệm thu KLHT mẫu của anh Thịnh, Word (để xem đích đến của Câu 4): https://drive.google.com/file/d/1u8B4-rMLaCMNJXRw69YQA-rQs0ILTNxa/view
- Thư mục BBNT-HSTT gốc: https://drive.google.com/drive/folders/1Y4Q9u7ROXY0bbUToxcmbtDWony1XWkHT

Bộ hồ sơ này do lớp cung cấp, giữ nguyên để học. Một số lỗi nhỏ có sẵn trong hồ sơ là cố ý giữ lại: AI giỏi sẽ phát hiện, bạn quyết định có sửa hay không.

## 3. Nguyên tắc dùng AI với hồ sơ thật
1. Giao AI làm nháp, bạn duyệt: số liệu, căn cứ, chữ ký là trách nhiệm của bạn.
2. Dặn AI không bịa; thiếu thì ghi [cần bổ sung].
3. Bắt AI nêu "điểm cần xem lại" thay vì tự ý sửa.
4. Kiểm tra lại ít nhất các số tổng và số dòng trước khi nộp.

## 4. Thực hành

### Thực hành 1 – Prompt lập Bảng nghiệm thu vật liệu (Câu 1)
Dán vào Claude, gửi kèm file 1.2 BBNT VLDV (12 cặp phiếu). Nộp file Excel. Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b6-prompt/#cau1 , bấm Copy, dán vào Claude. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Mình gửi kèm file "1.2. BBNT VLDV.docx" gồm 12 cặp phiếu yêu cầu và biên bản nghiệm thu vật liệu, thiết bị đầu vào của công trình sửa chữa trụ sở Thuế cơ sở 5. Hãy lập BẢNG TỔNG HỢP NGHIỆM THU VẬT LIỆU.
1. Các cột: STT, Số phiếu, Ngày nghiệm thu, Vật liệu (đối tượng nghiệm thu), Kết quả.
2. Mỗi cặp phiếu và biên bản một dòng, đủ 12 dòng, theo đúng thứ tự trong file. Ngày, vật liệu và kết quả lấy đúng từ file.
3. Dưới bảng thêm mục "Điểm cần xem lại": chỗ không nhất quán bạn thấy (ví dụ đơn vị tính lạ, ngày lệch nhau). Chỉ nêu điều có thật, không tự sửa.
4. Xuất thành file Excel (.xlsx) và cho mình đường tải.
Không bịa số liệu hay thông tin. Chữ tiếng Việt có dấu đúng. Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

### Thực hành 2 – Prompt lập Bảng nghiệm thu công việc (Câu 2)
Dán vào Claude, gửi kèm file 1.1 BBNT CVXD (21 cặp phiếu). Nộp file Excel. Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b6-prompt/#cau2 , bấm Copy, dán vào Claude. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Mình gửi kèm file "1.1. BBNT CVXD.docx" gồm 21 cặp phiếu yêu cầu và biên bản nghiệm thu công việc xây dựng của công trình sửa chữa trụ sở Thuế cơ sở 5. Hãy lập BẢNG TỔNG HỢP NGHIỆM THU CÔNG VIỆC.
1. Các cột: STT, Số phiếu, Ngày nghiệm thu, Công việc và vị trí nghiệm thu, Kết quả.
2. Mỗi cặp phiếu và biên bản một dòng, đủ 21 dòng, đúng thứ tự trong file. Nếu một biên bản có nhiều công việc thì ghi gộp trong một ô.
3. Dưới bảng thêm mục "Điểm cần xem lại": chỗ không nhất quán bạn thấy (ví dụ tên đơn vị sử dụng ghi khác nhau giữa phiếu yêu cầu và biên bản). Chỉ nêu điều có thật, không tự sửa.
4. Xuất thành file Excel (.xlsx) và cho mình đường tải.
Không bịa số liệu hay thông tin. Chữ tiếng Việt có dấu đúng. Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

### Thực hành 3 – Prompt lập Bảng khối lượng và giá trị theo nhóm (Câu 3)
Dán vào Claude, gửi kèm file Mau-03c quyết toán A-B (Excel). Nộp file Excel. Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b6-prompt/#cau3 , bấm Copy, dán vào Claude. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Mình gửi kèm file "Mau-03c -quyết toán A-B.xlsx" (bảng tính giá trị quyết toán, 95 hạng mục chia 11 nhóm I đến XI). Hãy lập BẢNG KHỐI LƯỢNG VÀ GIÁ TRỊ THEO NHÓM.
1. Các cột: STT nhóm (I đến XI), Tên nhóm công việc, Số hạng mục, Giá trị (đồng, cộng cột Thành tiền của các hạng mục trong nhóm).
2. Cuối bảng có dòng Tổng cộng bằng công thức Excel; so sánh với tổng ghi trong file và báo mình khớp hay lệch.
3. Không tự tính lại đơn giá hay khối lượng; chỉ cộng số có sẵn.
4. Xuất thành file Excel (.xlsx) và cho mình đường tải.
Không bịa số liệu hay thông tin. Chữ tiếng Việt có dấu đúng. Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

### Thực hành 4 – Prompt soạn Biên bản nghiệm thu khối lượng hoàn thành kèm phụ lục (Câu 4)
Dán vào Claude, gửi kèm 3 bảng từ Câu 1, 2, 3. Nộp file PDF. Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b6-prompt/#cau4 , bấm Copy, dán vào Claude. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Mình gửi kèm 3 bảng đã làm: Bảng nghiệm thu vật liệu (Câu 1), Bảng nghiệm thu công việc (Câu 2), Bảng khối lượng và giá trị theo nhóm (Câu 3). Hãy soạn BIÊN BẢN NGHIỆM THU KHỐI LƯỢNG HOÀN THÀNH kèm các phụ lục.
THÔNG TIN CÔNG TRÌNH (dùng đúng như sau):
- Công trình: Sửa chữa trụ sở làm việc Thuế cơ sở 5 Thành phố Hồ Chí Minh; địa điểm 105-107 Phùng Hưng, phường Chợ Lớn, TP.HCM; gói thầu Xây dựng
- Biên bản số 01/BBNT-TTPHCM-DUCTCONS; hợp đồng số 2611/2025/HĐTC-Q5-DUCTCONS
- Chủ đầu tư: Thuế Thành phố Hồ Chí Minh; Tư vấn giám sát: Công ty CP Kỹ thuật Xây dựng Phương Nam; Nhà thầu thi công: Công ty CP Kỹ thuật Cơ khí Xây dựng Ductcons
- Giá trị nghiệm thu: 3.369.757.000 đồng (Ba tỷ, ba trăm sáu mươi chín triệu, bảy trăm năm mươi bảy nghìn đồng)
- Ngày ký biên bản và danh sách người ký: để trống (ngày ..... tháng ..... năm .....)
Cấu trúc: Phần đầu (quốc hiệu, tên biên bản, căn cứ: Luật Xây dựng, Nghị định 06/2021/NĐ-CP, hợp đồng); I. Các bên tham gia; II. Nội dung nghiệm thu và giá trị nghiệm thu (bằng số và bằng chữ); III. Kết luận; chữ ký các bên (để trống). Phụ lục 1: Mục lục hồ sơ chất lượng, gồm 8 loại hồ sơ với số lượng: biên bản kiểm tra điều kiện khởi công (1); biên bản chấp thuận vật tư (1); nghiệm thu vật liệu đầu vào (12 cặp); nghiệm thu công việc xây dựng (21 cặp); nghiệm thu nội dung công việc theo vị trí (1); nghiệm thu khối lượng hoàn thành (1); nghiệm thu hoàn thành và bàn giao (1); quyết toán, thanh lý hợp đồng (1). Phụ lục 2: Bảng Câu 1. Phụ lục 3: Bảng Câu 2. Phụ lục 4: Bảng Câu 3.
Quy tắc: bảng lấy đúng từ 3 bảng của mình, không đổi; thiếu thông tin thì ghi [cần bổ sung], không bịa. Khổ A4. Soạn trên Word rồi xuất PDF, cho mình đường tải file PDF.
Không bịa số liệu hay thông tin. Chữ tiếng Việt có dấu đúng. Không hiển thị tên bước hay nhắc lại các quy tắc này.
```

### Thực hành 5 – Prompt tạo Skill gộp 4 tác vụ thành một (Câu 5)
Dán vào Claude. Nộp file SKILL.md và file PDF do Skill sinh ra (tối đa 2 tệp). Mở trang prompt: https://iatchcmvn.github.io/prompts/ibsts-b6-prompt/#cau5 , bấm Copy, dán vào Claude. Prompt đầy đủ:

```
Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao bạn làm việc này cùng với mình.
Mình muốn đóng gói 4 tác vụ vừa làm (Câu 1 đến Câu 4) thành một Skill để lần sau chạy một lượt.
1. Hãy tạo cho mình một Skill từ nội dung SKILL.md dưới đây (cài vào AI của mình theo cách bạn cài được; nếu không cài trực tiếp được thì lưu thành file SKILL.md để mình tải về và cài).
2. Sau khi cài, chạy thử Skill trên bộ file thực hành của Bài 6 (file nghiệm thu vật liệu, file nghiệm thu công việc, bảng 03c, thông tin công trình) để ra file PDF Biên bản nghiệm thu khối lượng hoàn thành kèm phụ lục.
3. Báo mình các chỗ [cần bổ sung] và điểm cần xem lại để mình duyệt.
Không bịa số liệu hay thông tin. Chữ tiếng Việt có dấu đúng. Không hiển thị tên bước hay nhắc lại các quy tắc này.

NỘI DUNG SKILL.md:
---
name: ho-so-chat-luong-klht
description: Lập Biên bản nghiệm thu khối lượng hoàn thành kèm Mục lục hồ sơ chất lượng và 3 phụ lục (vật liệu, công việc, khối lượng) dạng PDF, chạy một lượt 4 tác vụ từ bộ biên bản nghiệm thu và bảng quyết toán. Dùng khi người dùng nói lập hồ sơ chất lượng, biên bản nghiệm thu khối lượng hoàn thành.
---
# Skill: Biên bản nghiệm thu khối lượng hoàn thành kèm hồ sơ chất lượng (chạy một lượt 4 tác vụ)

Mình muốn làm nhanh nhưng vẫn hiệu quả nên giao việc này cho AI làm cùng. AI tổng hợp và đối chiếu, người dùng quyết định và duyệt.

## Bước 0 - Hỏi và nhận đầu vào (DỪNG chờ trả lời)
Hỏi người dùng gửi đủ: (1) file biên bản nghiệm thu vật liệu đầu vào (Word); (2) file biên bản nghiệm thu công việc xây dựng (Word); (3) bảng giá trị quyết toán (Excel, các nhóm công việc và thành tiền); (4) thông tin công trình: tên công trình, địa điểm, số hợp đồng và ngày ký, chủ đầu tư, tư vấn giám sát, nhà thầu, giá trị nghiệm thu. Thiếu thứ nào thì nói rõ thiếu gì, không tự bịa.

## Bước 1 - Bảng tổng hợp nghiệm thu vật liệu
Mỗi cặp phiếu yêu cầu và biên bản một dòng: STT, Số phiếu, Ngày nghiệm thu, Vật liệu, Kết quả. Đủ số dòng theo file. Dưới bảng ghi "Điểm cần xem lại" chỉ với điều có thật.

## Bước 2 - Bảng tổng hợp nghiệm thu công việc
Mỗi cặp một dòng: STT, Số phiếu, Ngày nghiệm thu, Công việc và vị trí, Kết quả. Đủ số dòng theo file. Dưới bảng ghi "Điểm cần xem lại" chỉ với điều có thật.

## Bước 3 - Bảng khối lượng và giá trị theo nhóm
Cộng thành tiền từng nhóm công việc: STT nhóm, Tên nhóm, Số hạng mục, Giá trị. Dòng Tổng cộng bằng công thức; so với tổng trong file và báo khớp hay lệch.

## Bước 4 - Biên bản nghiệm thu khối lượng hoàn thành (file cuối)
Soạn: phần đầu (quốc hiệu, tên biên bản, căn cứ Luật Xây dựng, Nghị định 06/2021/NĐ-CP, hợp đồng); I Các bên tham gia; II Nội dung nghiệm thu và giá trị nghiệm thu (bằng số và bằng chữ); III Kết luận; chữ ký các bên để trống. Phụ lục 1 Mục lục hồ sơ chất lượng (8 loại hồ sơ và số lượng); Phụ lục 2 bảng bước 1; Phụ lục 3 bảng bước 2; Phụ lục 4 bảng bước 3. Xuất Word và PDF khổ A4.

## Bước 5 - Tự kiểm tra rồi giao
Kiểm tra: giá trị nghiệm thu khớp tổng bước 3; số dòng phụ lục khớp số lượng trong mục lục; ngày, số phiếu khớp file gốc; chữ tiếng Việt đúng dấu, không tràn lề. Báo người dùng các chỗ [cần bổ sung] và điểm cần xem lại để người dùng quyết.

## Quy tắc
- Không bịa số liệu, ngày, số phiếu hay tên đơn vị; thiếu thì ghi [cần bổ sung].
- Hồ sơ pháp lý, tài chính chỉ để tham khảo, người dùng chịu trách nhiệm duyệt và ký.
- Không nhập mật khẩu, thông tin thanh toán; không gửi hồ sơ ra ngoài khi chưa được người dùng cho phép.
- Chạy một lượt từ bước 1 đến 5, chỉ dừng ở bước 0 và khi cần người dùng quyết định.

```

### Skill mẫu để copy cho Câu 5
Skill mẫu đặt sẵn trên GitHub: https://raw.githubusercontent.com/iatchcmvn/prompts/main/ibsts-b6-skill/SKILL.md
Bạn có thể copy nội dung Skill mẫu, hoặc nhờ AI soạn Skill riêng của bạn từ 4 tác vụ đã làm. Nội dung đầy đủ nằm trong Prompt Câu 5 ở trên.

## 5. Nộp bài
Google Form Bài 6 có 5 câu, mỗi câu nộp một tệp:
- Câu 1: Bảng nghiệm thu vật liệu (Excel)
- Câu 2: Bảng nghiệm thu công việc (Excel)
- Câu 3: Bảng khối lượng và giá trị theo nhóm (Excel)
- Câu 4: Biên bản nghiệm thu khối lượng hoàn thành kèm phụ lục (PDF)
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
