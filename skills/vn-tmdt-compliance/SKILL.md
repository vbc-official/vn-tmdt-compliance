---
name: vn-tmdt-compliance
description: >-
  Chuẩn hóa pháp lý và kỹ thuật cho website thương mại điện tử Việt Nam theo
  Luật Thương mại điện tử 2025, Nghị định 248/2026/NĐ-CP và thể thức hành chính
  Nghị định 30/2020/NĐ-CP để nộp hồ sơ Thông báo (Mẫu số 01, Tích xanh) hoặc
  Đăng ký (Mẫu số 02 & Đề án Mẫu số 05, Tích đỏ) trên online.gov.vn. Dùng khi
  kiểm tra website TMĐT, bổ sung 09 trang chính sách, chuẩn hóa chân trang Điều 4,
  thêm checkbox rà soát đơn hàng Điều 12, hoặc xuất bộ PDF hồ sơ chuẩn NĐ 30/2020.
---

# VN TMĐT Compliance

## Mục đích và giới hạn

- Đưa một website thương mại điện tử Việt Nam đạt điều kiện thẩm định của Sở Công Thương (Thông báo Tích xanh) hoặc Cục TMĐT&KTS (Đăng ký Tích đỏ) theo quy trình 06 giai đoạn dưới đây.

- Không thay thế tư vấn pháp lý chuyên sâu hay quyết định của cơ quan thẩm định. Doanh nghiệp tự rà soát nội dung trước khi ký số, đóng dấu và nộp hồ sơ.

- Kiểm chứng điều khoản, mẫu biểu và thời hạn từ văn bản hiện hành trên nguồn chính thức trước khi kết luận. Không bịa số hiệu văn bản, điều khoản hay yêu cầu thẩm định.

- Không đưa thông tin ĐKKD, CCCD thật, tài khoản ngân hàng thật hoặc thư mục hồ sơ đã điền dữ liệu lên kho mã công khai. Chỉ dùng dữ liệu mẫu trong `templates/tmdt-profile.sample.json`.

- Không gắn logo "Đã thông báo/đăng ký BCT" khi chưa có kết quả duyệt chính thức.

## Thành phần đi kèm

- Đọc tài liệu chuyên môn trong [references](references/) trước khi kết luận phân loại thủ tục hay xuất hồ sơ.

  - [phan-loai-thu-tuc-nd248.md](references/phan-loai-thu-tuc-nd248.md) phân loại Miễn trừ, Thông báo (Mẫu 01), Đăng ký (Mẫu 02 & Đề án 05) và lưu ý chuyển đổi mô hình.

  - [the-thuc-van-ban-nd30.md](references/the-thuc-van-ban-nd30.md) nêu quy tắc thể thức PDF chuẩn Nghị định 30/2020/NĐ-CP và nguyên tắc ký số.

  - [checklist-tham-dinh-so-cong-thuong.md](references/checklist-tham-dinh-so-cong-thuong.md) là danh mục kiểm tra thực tế cho hồ sơ Thông báo (Tích xanh).

  - [ho-so-san-trung-gian-mau02-05.md](references/ho-so-san-trung-gian-mau02-05.md) hướng dẫn hồ sơ Đăng ký Sàn trung gian (Tích đỏ).

- Dùng biểu mẫu và thành phần giao diện trong [templates](templates/) gồm `tmdt-profile.sample.json`, `00-quyet-dinh-ban-hanh.html`, `00-to-khai-mau-so-01.html`, các quy định `01` đến `09`, `tom-tat-7-muc-ke-khai.txt` và `TmdtLegalComponents.tsx`.

- Chạy công cụ trong [tools](tools/) gồm `build-dossier-pdfs.cjs` để xuất trọn bộ PDF chuẩn NĐ 30/2020, HTML đăng web và bản gộp 1-file mỗi dòng, cùng `audit-live-site.cjs` để kiểm tra HTTP 200 cho 9 trang chính sách, chân trang Điều 4 và checkbox đặt hàng Điều 12.

## Giai đoạn 1: Phân loại mô hình TMĐT

- Xác định website thuộc nhóm nào theo [phan-loai-thu-tuc-nd248.md](references/phan-loai-thu-tuc-nd248.md) trước khi soạn bất kỳ văn bản nào.

- Chỉ giới thiệu, không đặt hàng online thì thuộc diện Miễn trừ.

- Tự bán hàng hóa hoặc dịch vụ của chính mình, có đặt hàng online thì làm Thông báo (Mẫu số 01) gửi Sở Công Thương.

- Cho bên thứ ba mở gian hàng hoặc bán hàng thì làm Đăng ký (Mẫu số 02 + Đề án Mẫu số 05) gửi Cục TMĐT&KTS.

## Giai đoạn 2: Thu thập hồ sơ pháp nhân

- Đọc trực tiếp Giấy chứng nhận ĐKDN/ĐKHKD, không tự suy đoán, rồi điền vào `tmdt-profile.json` theo mẫu `templates/tmdt-profile.sample.json`.

- Ghi tên tổ chức tiếng Việt và tiếng Anh nếu có, MST/MSDN, ngày đăng ký lần đầu, lần thay đổi gần nhất nếu có, nơi cấp, địa chỉ trụ sở chính xác từng chữ, người đại diện kèm chức danh và CCCD, SĐT và email trên ĐKKD, đơn vị lưu trữ (`ispName`).

- Xác nhận với chủ sở hữu số và ngày ban hành Quyết định (`issueNo`, `issueDate`), hotline và email hỗ trợ, giờ làm việc, tài khoản ngân hàng nhận thanh toán, giá niêm yết đã gồm hay chưa gồm VAT, chính sách hoàn tiền và SLA.

## Giai đoạn 3: Công bố đủ 09 văn bản quy định trên website

- Công bố `/chinh-sach-bao-mat` theo Điều 5 NĐ 248, bắt buộc có quy trình 04 bước hạn chế xử lý, xóa, hủy dữ liệu cá nhân.

- Công bố `/co-che-giai-quyet-khieu-nai` theo Điều 7 NĐ 248, bắt buộc có bảng SLA thời hạn phản hồi ban đầu và giải quyết theo từng loại sự cố.

- Công bố `/chinh-sach-gia` theo Điều 8 NĐ 248, nêu rõ đã gồm hay chưa gồm VAT 10% và hiển thị tách bạch ở checkout.

- Công bố `/chinh-sach-thanh-toan` theo Điều 10 NĐ 248.

- Công bố `/dieu-kien-cung-cap-dich-vu` theo Điều 9 & 15 NĐ 248, nêu rõ thời hạn sử dụng, thông số kỹ thuật, gia hạn và giới hạn kỹ thuật nếu bán dịch vụ số hoặc hạ tầng.

- Công bố `/chinh-sach-hoan-tien-cham-dut-dich-vu` theo Điều 13, 14, 16 NĐ 248 về phương thức bàn giao hoặc vận chuyển, chấm dứt dịch vụ, đổi gói và bồi hoàn SLA.

- Công bố `/ho-tro-truc-tuyen` với kênh tiếp nhận và giờ làm việc.

- Công bố `/dieu-khoan` gồm điều khoản sử dụng và trình tự rà soát đơn hàng 04 bước theo Điều 12 Luật TMĐT 2025.

- Công bố riêng `/quyen-va-nghia-vu-cua-cac-ben` theo Điều 6 NĐ 248 & Khoản 1 Điều 11 Luật TMĐT 2025. Đây là văn bản bắt buộc công khai riêng tại chân trang.

- Kiểm tra cả 09 đường dẫn trả HTTP 200 trên website thật trước khi xuất hồ sơ.

## Giai đoạn 4: Chuẩn hóa chân trang và checkbox đặt hàng

- Hiển thị ở chân trang mọi màn hình tên tổ chức, MST, ngày cấp và nơi cấp, địa chỉ, người đại diện, hotline, email và đủ 09 đường dẫn chính sách. Tham chiếu `templates/TmdtLegalComponents.tsx`.

- Đặt tại trang đặt mua và thanh toán một `<input type="checkbox">` mặc định chưa tích, khóa nút Đặt hàng hoặc Thanh toán cho đến khi người mua tích chọn đồng ý, kèm link mở tab mới theo Điều 12 Luật TMĐT 2025.

- Không dùng dòng chữ ngầm định kiểu "Bấm Đặt hàng là đồng ý..." thay cho checkbox.

## Giai đoạn 5: Xuất và gộp PDF chuẩn Nghị định 30/2020/NĐ-CP

- Chạy `tools/build-dossier-pdfs.cjs` để tạo `00-To-khai-Mau-so-01-ND248-2026.pdf`, `00-Quyet-dinh-...pdf`, các Quy định `01` đến `09` và bản gộp cho các dòng 1-file trên cổng. Dòng 5 gộp `05+08+09`. Dòng 8 gộp Tờ khai, Quyết định, `08` và `09`.

- Tạo `tom-tat-7-muc-ke-khai.txt` khớp 100% số và ngày Quyết định cùng URL thực tế trên web.

- Chạy `tools/audit-live-site.cjs` để xác nhận toàn bộ link HTTP 200, chân trang đạt chuẩn và checkout có checkbox. Không vượt chặn WAF hoặc CAPTCHA nếu gặp.

## Giai đoạn 6: Ký số và nộp hồ sơ trên online.gov.vn

- Với hồ sơ Thông báo (Tích xanh), lưu nháp bằng nút `Lưu` trước để kiểm tra, sau đó ký số USB Token hoặc ký đóng dấu scan rồi bấm `Gửi duyệt hồ sơ`.

- Với hồ sơ Đăng ký (Tích đỏ), tải lên file PDF đã ký số ngay từ đầu vì hệ thống bắt buộc và báo lỗi `[100103]` nếu chưa ký. Sau khi ký số, tuyệt đối không chỉnh sửa hay ghép lại file PDF.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Kiểm tra website thật bằng `tools/audit-live-site.cjs` trước khi xuất PDF để tránh hồ sơ khai URL không mở được.

- Rà soát lại phân loại thủ tục mỗi khi mô hình kinh doanh thay đổi, đặc biệt khi website bắt đầu cho bên thứ ba bán hàng.

- Giữ một bản `tmdt-profile.json` duy nhất làm nguồn dữ liệu cho mọi văn bản để số Quyết định, URL và thông tin pháp nhân không lệch nhau giữa các file.
