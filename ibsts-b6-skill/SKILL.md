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
