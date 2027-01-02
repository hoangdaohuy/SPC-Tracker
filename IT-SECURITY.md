# Dành cho bộ phận IT · For IT and security reviewers
SPC Tracker 1.4.1. Trang này giúp bạn tự kiểm, không thay cho việc duyệt nội bộ. **Chưa có tổ chức nào đánh giá hay chứng nhận bảo mật app này.** Một người dùng đã tự kiểm độc lập bản 1.3.0, xem bên dưới.

## Chọn bản nào
| Ai dùng | File | Kết nối mạng |
|---|---|---|
| Người dùng cá nhân | `SPC-Tracker-1file.html`, `.zip`, `Setup.exe` | Chỉ khi người dùng tự bấm "Gửi cho AI" hoặc "Gửi góp ý" |
| Nhà máy, máy công ty | **`SPC-Tracker-Offline.html`** | **Không.** Trình duyệt chặn mọi yêu cầu mạng của app; phần hỏi AI bị ẩn |

Cách tính và biểu đồ ở hai bản giống nhau. Bản Offline không cần cài, không cần quyền quản trị.

## Thông tin để duyệt
| Câu hỏi | Trả lời |
|---|---|
| App là gì? | Một file HTML tĩnh chạy trong Chrome. Không có máy chủ, tài khoản, dịch vụ nền hay tiện ích trình duyệt |
| Số liệu đi đâu? | Ở lại trên máy. File Excel/CSV được đọc trong trình duyệt |
| Có lưu lại không? | **Bản Offline: mặc định không** (chỉ giữ tạm trong thẻ đang mở, đóng thẻ là hết). Các bản khác lưu bảng gần nhất trong `localStorage`, không mã hoá. Chrome dùng chung chỗ này cho mọi file HTML mở từ ổ đĩa, nên một file HTML khác trên cùng máy có thể đọc được. Tắt bằng ô "Nhớ số liệu lần trước", xoá bằng nút Xoá |
| Chống chèn mã? | Content-Security-Policy `default-src 'none'`; chỉ chạy các đoạn mã có SHA-256 ghi sẵn trong file. Mã của app không dùng `eval` hay `new Function`. Trong thư viện đóng kèm có 2 chỗ `new Function`, bị Content-Security-Policy chặn khi chạy |
| Hỏi AI gửi gì đi? (bản thường) | Tên cột, kiểu dữ liệu, số dòng và câu hỏi; không gửi giá trị đo. API key không được lưu |
| Thư viện | plotly.js 2.35.2 (MIT), SheetJS CE 0.20.3 (Apache-2.0), đóng sẵn trong file, không tải từ CDN |
| Chữ ký số | Chưa có. Kiểm file bằng SHA-256 ghi ở trang phát hành |

## Tự kiểm trong 5 phút
1. So mã băm: `Get-FileHash .\SPC-Tracker-Offline.html` (PowerShell) với trang phát hành.
2. Mở file bằng trình soạn thảo, tìm `connect-src`: bản Offline chỉ có `data: blob:`, không có địa chỉ web nào.
3. Mở app, bấm F12, thẻ Network, dán số liệu và vẽ: không có yêu cầu nào ra ngoài.
4. Chặn Internet của máy rồi dùng lại: app vẫn chạy.

## Đã tự thử (làm trên bản 1.3.0, 02/01/2027)
Các phép thử trong mục này do tác giả tự làm. Bản 1.4.0 và 1.4.1 không thêm kết nối mạng hay thư viện nào; mục "SQL Server?" chỉ là trang hướng dẫn, app không tự nối vào máy chủ. ChatGPT, Gemini, DeepSeek, Qwen, Grok và Mistral được hỏi nên thử gì (chỉ đọc mô tả, không xem mã nguồn); cách nào chưa thử thì làm thêm.
- Bảng chứa 8 kiểu chèn mã (`<script>`, `onerror`, `javascript:`, iframe, công thức Excel…) ở tên cột và ô chữ, chạy qua 181 mục và qua file CSV: không đoạn nào chạy.
- Dựng máy chủ thật trên máy rồi thử gửi dữ liệu ra bằng fetch, ảnh, iframe, script, CSS, font, form, worker…: không yêu cầu nào tới được máy chủ. Thêm mã lạ vào trang: bị chặn.
- Báo cáo HTML và ảnh SVG tải về từ bảng có mã lạ: mở bằng Chrome không chạy mã. File Excel, Word, PowerPoint xuất ra: không có macro, không có công thức lạ, không có liên kết ra ngoài.
- File Excel xấu (khai vùng quá lớn, thực thể ngoài, nội dung rác), công thức lồng sâu, bộ nhớ trình duyệt bị sửa: app không chạy mã lạ, không treo.
- Câu trả lời giả của AI có kèm mã: không chạy. Nội dung gửi đi chỉ có tên cột, kiểu, số dòng và câu hỏi.
- Đặt 12 DLL cùng tên DLL của Windows cạnh bộ cài: bộ cài không nạp cái nào.
- **Hai chỗ tìm ra và đã sửa ở 1.3.0:** file Excel khai vùng quá lớn làm app treo; bảng đang nhớ bị file HTML khác đọc được (bản Offline nay mặc định không nhớ, các bản khác vẫn còn, xem bảng trên).
- Lỗi đã công bố của hai thư viện (CVE-2023-46308 của plotly.js; CVE-2023-30533, CVE-2024-22363 của SheetJS) đều đã được vá ở phiên bản đang dùng.

## Người dùng kiểm độc lập (bản 1.3.0, 02/01/2027)
Thuong Le kiểm theo lời mời của tác giả, có dùng Claude (cùng loại AI đã viết app), chỉ dùng số liệu giả.
- Mã băm của 3 file và bản zip khớp trang phát hành.
- Bản Offline: theo dõi mọi yêu cầu mạng khi vẽ 15 loại biểu đồ và xuất 5 kiểu file, không gói nào ra ngoài. Chủ động gửi bằng fetch, XHR, sendBeacon, ảnh, WebSocket, form: đều bị chặn.
- Mã lạ và công thức lạ trong bảng không chạy, cả trong app lẫn file xuất ra.
- Hỏi AI (bản thường): không gửi giá trị đo, API key không bị lưu.
- Tìm ra 4 điểm nhẹ: bộ cài chưa ký số; các bản thường lưu bảng không mã hoá; file hỏng đọc thành bảng vô nghĩa (**đã sửa ở 1.4.1**); cần nói rõ `new Function` trong thư viện (đã ghi ở bảng trên).
- Chưa thử: cài và gỡ trên máy ảo, trình duyệt khác ngoài Chrome.

## Giới hạn cần biết
- Mã nguồn chưa công khai; mã trong file đã được nén. Cần xem mã để duyệt nội bộ thì liên hệ tác giả.
- App được viết với trợ giúp của AI. Phần lớn kiểm thử do tác giả tự làm.
- Liên kết ra GitHub hoặc Gmail trong app vẫn mở trang web khi người dùng bấm vào.
- CSP không bảo vệ khi chính file bị người khác sửa. Hãy tải từ trang phát hành, so SHA-256 và đặt ở thư mục chỉ đọc.
- Bản Offline và bản cài dùng đến hết 05/07/2027, bản web và portable đến hết 09/03/2027, sau đó cần tải bản mới.

*English summary: single static HTML file, no server, no account. Use `SPC-Tracker-Offline.html` on company machines: its Content-Security-Policy blocks all network requests and only hash-listed scripts can run. Not independently audited, not code-signed; verify the SHA-256 on the release page.*

Báo lỗi bảo mật: dùng [Issues](https://github.com/hoangdaohuy/SPC-Tracker/issues), đừng kèm số liệu thật.
