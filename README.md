# Vẽ Thống Kê · SPC Tracker (bản demo)

Công cụ vẽ biểu đồ và thống kê chất lượng, làm dưới góc nhìn của một process engineer làm việc với SPC và IATF 16949. Chạy bằng Google Chrome, có bản cài và bản mở thẳng.

*A free demo tool for SPC charts and quality statistics, made by a process engineer. [Free download for Windows](https://github.com/hoangdaohuy/SPC-Tracker/releases/latest/download/SPC-Tracker-Setup.exe) (needs Google Chrome). Interface in English, Vietnamese, German, French, Spanish and Chinese. Videos are in Vietnamese.*

## ⬇️ Tải app miễn phí
![Lượt tải cộng dồn](https://img.shields.io/github/downloads/hoangdaohuy/SPC-Tracker/total?label=l%C6%B0%E1%BB%A3t%20t%E1%BA%A3i) **1.839** lượt tải cộng dồn mọi bản (tính đến 02/01/2027; huy hiệu tự cập nhật).

### [Tải bản cài cho Windows](https://github.com/hoangdaohuy/SPC-Tracker/releases/latest/download/SPC-Tracker-Setup.exe) (nên dùng, mỗi bản 6 tháng, 3,7 MB)
1. Tải `SPC-Tracker-Setup.exe`, bấm đúp để cài. Không cần quyền quản trị, không cần tài khoản. Máy cần có Google Chrome.
2. File chưa có chữ ký số nên Windows có thể cảnh báo: bấm **More info**, rồi **Run anyway**.
3. Mở app từ biểu tượng trên màn hình, bấm **Dùng số liệu mẫu** để xem thử, hoặc dán bảng số liệu từ Excel.

**Chỉ muốn thử nhanh?** [Tải SPC-Tracker-1file.html](https://github.com/hoangdaohuy/SPC-Tracker/releases/latest/download/SPC-Tracker-1file.html), bấm đúp là mở, không cài gì. Bản này dùng được 66 ngày.

**Dùng trên máy công ty?** [Tải bản Offline](https://github.com/hoangdaohuy/SPC-Tracker/releases/latest/download/SPC-Tracker-Offline.html): cùng cách tính, trình duyệt chặn mọi kết nối mạng của app. Gửi kèm trang [dành cho bộ phận IT](IT-SECURITY.md) để IT xem trước khi duyệt.

**Hạn dùng của bản 1.4.1:** bản cài và Offline đến hết 05/07/2027, bản web và portable đến hết 09/03/2027. Sau đó tải bản mới miễn phí. Góp ý bằng nút 💬 trong app. [Xem các bản phát hành](https://github.com/hoangdaohuy/SPC-Tracker/releases).

## 🧭 Vì sao có nhiều bản?
Cả bốn file tính giống hệt nhau, chỉ khác cách mở và cách dùng ở công ty.

| Bạn là ai | Tải file nào | Mỗi bản dùng | Vì sao |
|---|---|---|---|
| Dùng lâu dài (nên dùng) | `SPC-Tracker-Setup.exe` | 6 tháng | Có biểu tượng trên màn hình. Cài bản mới là thay bản cũ, không mở nhầm bản còn lỗi đã sửa. Gỡ được như phần mềm bình thường |
| Muốn thử nhanh | `SPC-Tracker-1file.html` | 66 ngày | Bấm đúp là mở. Không khuyến nghị dùng lâu dài vì file hay bị chép qua nhiều máy, dễ còn mở bản cũ |
| Dùng ở nhà máy, cần IT duyệt | `SPC-Tracker-Offline.html` | 6 tháng | IT lo nhất là số liệu đi ra ngoài: bản này bị trình duyệt chặn mọi kết nối mạng |
| Muốn chép qua USB, có kèm hướng dẫn | `SPC-Tracker.zip` | 66 ngày | Giải nén là chạy |

![Giao diện app: thanh biểu tượng ở trên, số liệu bên trái, báo cáo năng lực bên phải](anh/01-giao-dien.png)

*Số liệu trong ảnh là giả định.*

## 🔊 Video có lồng tiếng Việt
### ▶️ [Bấm vào đây để xem video](https://hoangdaohuy.github.io/SPC-Tracker/)

- Bản cho điện thoại: [giới thiệu 45 giây](https://hoangdaohuy.github.io/SPC-Tracker/video/gioi-thieu-dien-thoai.mp4), [hướng dẫn 1 phút 9 giây](https://hoangdaohuy.github.io/SPC-Tracker/video/huong-dan-dien-thoai.mp4)
- Bản đầy đủ: [giới thiệu 2 phút 57 giây](https://hoangdaohuy.github.io/SPC-Tracker/video/gioi-thieu.mp4), [hướng dẫn 3 phút 15 giây](https://hoangdaohuy.github.io/SPC-Tracker/video/huong-dan.mp4)
- 9 tình huống thực tế của process engineer (từ mua máy đến release line): [xem 2 phút 23 giây](https://hoangdaohuy.github.io/SPC-Tracker/video/9-tinh-huong.mp4)

## 🔬 Kiểm thử: MSA cho chính phần mềm
Trước khi tin số đo, kỹ sư kiểm cây thước. Trước khi tin "test đã qua", tôi kiểm xem bộ test có bắt được lỗi không.

![Một trang: MSA cho bộ kiểm thử của SPC Tracker](anh/msa-bo-kiem-thu.png)

| Câu hỏi | Kết quả (31/12/2026 và 01/01/2027) |
|---|---|
| Đổi số liệu theo quy luật thì kết quả có đổi đúng không? | **11.610.404** phép so trên 360.000 bộ số khác nhau, sai 0 |
| Tính có đúng không? | **37/39** giá trị NIST chứng nhận đúng từ 6 chữ số; 2 giá trị còn lại đúng khoảng 3 chữ số, ở bộ khó nhất |
| Bộ kiểm có bắt được lỗi không? | Phán đúng **257/259** ở 12 hàm SPC cốt lõi: lọt 2/129 mã lỗi, báo oan 0/130 mã tốt |
| Có khớp chuẩn bên ngoài không? | **134/136** mục so với 10 bộ số liệu tham chiếu ISO/TR 11462-3:2020; **14/14** giá trị ví dụ AIAG MSA 4 (Gage R&R, kappa, tuyến tính) |
| Kiểm lại lần hai, số liệu khác và đáp số từ SciPy? | **27.489** giá trị trên 6.468 bảng mới, lệch 1, ở số lẻ thứ ba, do app cố ý làm tròn xuống khi Cpk sát ngưỡng (I-MR, Xbar-R, Cpk, t-test, ANOVA, Levene, Bartlett, Mann-Whitney, hồi quy, tương quan, Weibull, khi bình phương) |
| Các chỉ số có mâu thuẫn nhau không? | 16 ràng buộc, **5.952** lượt kiểm, vi phạm 0. Ví dụ Cpk ≤ Cp, GRR² = EV² + AV², p < 0,05 khi khoảng tin cậy không chứa 0 |
| Số liệu không chuẩn: Pp/Ppk theo phân vị có đúng không? | So với SciPy trên 248 bảng, trong đó 216 bảng không chuẩn: lệch 0 |
| Cố làm app vỡ thì sao? | 181 mục × 13 bảng xấu và 12 giá trị lạ ở mỗi ô nhập: sửa hết các chỗ hiện số vô nghĩa |
| Giao diện có dùng được không? | **238/238** việc của người dùng giả lập |

**Kiểm chéo với 6 AI khác (02/01/2027):** 1.000 bảng, 20 loại phân tích. ChatGPT, Gemini, DeepSeek, Qwen, Grok, Mistral tự viết mã tính, không được xem đáp số của app. Trong 65 chỉ số so được, chỉ số nào cũng có ít nhất 1 AI ra đúng như app trên đủ 50 bảng, 61 chỉ số có từ 3 AI trở lên. Chỗ lệch nào cũng đã tìm ra nguyên nhân, không chỗ nào do app tính sai. Mã của vài AI phải sửa lỗi đọc dữ liệu mới chạy được. Đợt này mới kiểm 20 trong 181 loại.

**Về ISO/TR 11462-3:** đây là bộ số liệu quốc tế để kiểm phần mềm SPC, hãng Q-DAS (qs-STAT) cũng dùng để tự kiểm. So giới hạn kiểm soát Xbar-S, Xbar-R, I-MR, chỉ số Pp/Ppk và tín hiệu bất thường. Hai mục lệch là cùng một điểm (nhóm 39, bộ 4): trung bình nhóm cao hơn UCL nên app báo vượt trên, giống kết quả của qs-STAT, còn bảng tham chiếu bản mình có lại xếp vào vượt dưới. Đáp số lấy từ tài liệu kiểm số do Hexagon Q-DAS công bố. Đây là **tự kiểm, không phải chứng chỉ**; ISO không cấp chứng chỉ theo tài liệu này. Chưa so biểu đồ trung vị và các phân bố không chuẩn.

**Có thể khác phần mềm ở công ty bạn:** app tính theo công thức công bố. Phần mềm chuyên dụng như qs-STAT, hoặc mẫu tính riêng của từng công ty, có thể tự chọn phân bố, xử lý giá trị ngoại lai hay cách ước lượng σ theo quy tắc riêng, nên có trường hợp ra số khác. Trước khi so, hãy kiểm hai bên có cùng phân bố, cùng cách tính σ và cỡ nhóm con không. Hồ sơ chính thức thì theo phần mềm và quy định công ty.

**Còn yếu:** ở các hàm ngoài 12 hàm cốt lõi (Weibull, đọc file, xuất code Python...), bộ kiểm bắt 256/285 lỗi cố ý (90%), báo oan 0/150. Đề kiểm và bộ kiểm cùng do một AI viết, chưa có bên thứ ba soát.

## 🆕 Có gì mới
**Bản 1.4.1 (02/01/2027), đang phát hành:**
- **Sửa lỗi đọc file hỏng:** file Excel hỏng, hoặc ảnh, PDF bị đổi đuôi thành `.xlsx`, `.csv` từng bị đọc thành bảng vô nghĩa mà không báo. Nay app báo không đọc được. File Excel lỡ đặt đuôi `.csv` vẫn mở đúng.
- Cách tính không đổi so với 1.4.0.
- **Kiểm an ninh độc lập:** **Thuong Le** kiểm bản 1.3.0 (02/01/2027), có dùng Claude, dựng máy nhận và thử 6 đường gửi dữ liệu: không lấy được dữ liệu ra khỏi bản Offline, mã lạ trong bảng không chạy, API key không bị lưu. Lỗi đọc file hỏng ở trên cũng do bạn ấy tìm ra. Việc cài và gỡ trên máy ảo chưa thử.

**Bản 1.4.0 (02/01/2027):**
- **Lấy số từ SQL Server qua Excel:** bấm "SQL Server?" cạnh mục Số liệu, có hướng dẫn từng bước. App không tự nối vào máy chủ.
- **Biểu đồ cột có thanh sai số** (SD, SE, CI) và ngoặc đánh dấu nhóm nào khác nhau. Gõ "ngoặc" ở ô tìm. Cảm ơn **Nguyễn Hoàng Nam** góp ý.
- **Biểu đồ dòng chảy Sankey:** thấy số lượng đi đâu qua từng công đoạn. Công đoạn nào vào, ra không khớp thì app nhắc.
- **Thống kê mô tả** có histogram, box plot và khoảng tin cậy 95% của trung bình, trung vị trong cùng một hình.
- **Hai lý thuyết cho số khác nhau thì hiện cả hai** (so nhóm, khoảng tin cậy trung vị), nói vì sao khác và ghi bài báo gốc.
- **Báo cáo năng lực:** số liệu không chuẩn thì tích "Đổi phân bố khác", app gợi ý phân bố nào khớp, bạn tự chọn và ghi lý do. Không tích thì mọi số như cũ.
- **Sửa lỗi kết quả cũ còn nằm lại:** chưa có số liệu mà đổi sang mục khác thì hình và số của mục trước vẫn hiện. Nay được dọn sạch. Lỗi này tìm ra nhờ thử tổ hợp từng cặp (mục × ngôn ngữ × bảng).
- Khung bên trái gọn hơn, các ô luôn ngang hàng nhau ở mọi thứ tiếng.

**Bản 1.3.0 (02/01/2027):**
- **Thêm 4 thứ tiếng và chế độ EN+VI:** Đức, Pháp, Tây Ban Nha, Trung Quốc. EN+VI hiện tiếng Việt là chính, tiếng Anh nhỏ đi kèm. Đổi ở ô nhỏ góc trên bên phải; báo cáo và file xuất đổi theo. Bốn thứ tiếng mới do AI dịch, chưa có người bản ngữ đọc lại, thấy chữ nào sai thì nhắn mình.
- **Nên dùng bản cài:** mỗi bản 6 tháng. Bản web và portable để dùng thử, mỗi bản 66 ngày. Trên bản web, bấm **Vì sao?** ở đầu trang để xem lý do.
- Ô ngôn ngữ ghi đúng thứ tiếng đang hiện. Cảm ơn **Đức** đã chỉ ra.
- Vẽ hàm số với khoảng quá rộng: trước đây đứng 4 đến 9 giây và có thể vẽ sai mà không báo. Nay nhanh và có nhắc.
- Bấm lưu hai ảnh liền nhau không còn hỏng ảnh.
- **Bản Offline không nhớ số liệu lần trước**, trừ khi bạn tự bật. Lý do: trên cùng máy, một file HTML khác mở bằng Chrome có thể đọc được bảng mà app đang nhớ. Các bản còn lại vẫn nhớ như cũ; số liệu mật hoặc máy dùng chung thì nên tắt ô này.
- File Excel khai báo vùng dữ liệu quá lớn không còn làm app treo.
- Cách tính không đổi: 1.000 bảng chạy qua bản 1.2.3 và 1.3.0 ra kết quả giống hệt.

**Bản 1.2.3 (02/01/2027):**
- Sửa lỗi trên điện thoại: xem một số báo cáo rồi đổi sang bản đồ nhiệt, đường mức hoặc ma trận tương quan thì hình bị trắng. Cách tính không đổi.

**Bản 1.2.2 (01/01/2027):**
- **Báo cáo đánh giá người kiểm (OK/NG), nên xem lại nếu đã dùng:** với bảng 4 cột, app có thể tự chọn ngược cột "chấm" và cột "đáp án chuẩn", làm tỉ lệ bỏ sót và báo nhầm bị đổi chỗ. Nay app chọn theo tên cột và ghi rõ đáp án lấy từ cột nào.
- **Tổng chi phí sở hữu (TCO), nên xem lại nếu đã ghi tiền thanh lý bằng số dương:** app hỏi lại đó là tiền thu về hay phải chi, không tự cộng vào chi phí.
- **OEE:** ca thiếu số liệu thì app dừng lại và chỉ rõ dòng, không âm thầm bỏ cả ca.
- **Tự chọn cột số đo:** mọi mục bỏ qua cột số lô, mã, số máy. Tên cột gõ không dấu ("So lo", "Nhom") cũng nhận ra.
- **Xbar-R** báo khi thiếu một dòng làm lệch nhóm. **Histogram có Cpk** và **biểu đồ MA** nhắc khi các dòng sai thứ tự ngày.
- Số lớn viết "1 900", không viết "1,900". Bảng quá lớn không nhớ được thì app nói. Hai nhà thầu bằng điểm thì ghi là bằng điểm.

Chín điểm này do **Thuong Le** tìm ra khi kiểm lại bản 1.2.1.

**Bản 1.2.1 (01/01/2027):**
- **Số liệu không chuẩn:** báo cáo Cpk thêm Pp/Ppk theo phân vị (ISO 22514-2). App thử 8 phân bố (chuẩn, lô-ga chuẩn, Weibull, Gamma, logistic, log-logistic, mũ, nửa chuẩn) và ghi rõ đã dùng phân bố nào. Theo cách này chưa đủ thì ghi "chưa kết luận", không ghi "đạt".
- **Giá trị nằm quá xa:** chỉ ra số nào, dòng nào, và Ppk nếu không tính chúng. App không tự bỏ số nào.
- **Ghi rõ cách tính σ** trong báo cáo Cpk, để đối chiếu với phần mềm khác hoặc mẫu của công ty.

**Bản 1.2 (01/01/2027):**
- **Bản Offline cho máy công ty:** trình duyệt chặn mọi kết nối mạng của app, kèm trang [dành cho bộ phận IT](https://github.com/hoangdaohuy/SPC-Tracker/blob/main/IT-SECURITY.md).
- **Đối chiếu với chuẩn bên ngoài:** 10 bộ số liệu tham chiếu của ISO/TR 11462-3:2020 và ví dụ trong AIAG MSA 4 (xem mục Kiểm thử).
- **Đổi mục không mất thiết lập:** cột đã chọn và LSL/USL được giữ. Mọi mục lấy cùng một cột số đo, bỏ qua cột số thứ tự.
- **Nhắc khi số liệu đáng ngờ:** dòng không theo thứ tự ngày (có nút xếp lại), tên nhóm chỉ khác chữ hoa, dòng trống giữa các số, quên cột trạng thái ở báo cáo tuổi thọ, CSV từ HMI bị dồn cột, X và Y trùng cột.
- **Số hiện rõ hơn:** thêm 2 số lẻ so với số liệu gốc; Cpk sát ngưỡng hiện 3 số lẻ.
- **Nhớ số liệu lần trước** trên máy bạn: tắt được, có nút Xoá. Máy dùng chung thì nên tắt ô này.
- **Dễ truy lại:** báo cáo xuất ra ghi giờ tính, phiên bản app và các thiết lập đã chọn. File không mở được thì kết quả cũ bị xoá, không để hiểu nhầm.
- **Khó vỡ hơn:** ô số để trống hoặc gõ nhầm chữ thì app nói rõ ô nào, báo cáo không còn hiện "null"; gõ số lạ không còn làm app treo ở mục hệ số gia tốc.
- **Không báo "đạt" vội:** Cpk đủ mà Ppk chưa đủ thì ghi "chưa kết luận". Báo cáo tự kiểm chéo Cpk = Cp(1−k), Ppk = Pp(1−k), nhắc khi Ppk cao hơn hẳn Cpk.
- **Xbar-R:** nhắc khi nhóm con đang trộn hai nhóm trong bảng, hoặc mọi nhóm có R = 0.
- **Gọn hơn:** mở lần đầu chỉ hiện tiếng Việt, nút EN để đổi.
- Nút xuất gom vào một bảng; thêm mục "Có gì mới" trong app.

**Bản 1.1.5:** sửa các chỗ ra số sai: một cột số có dấu ngăn hàng nghìn ("1,234.5") bị cắt đôi, số lớn dao động nhỏ hiện UCL/LCL giống nhau, chu kỳ máy quên thời gian đổi mã, gõ 0.9 thay cho 90%, Wilcoxon ghép cặp, báo động oan khi điểm nằm đúng đường trung bình. Phần lớn nhờ báo cáo của Thuong Le.

**Bản 1.1.4:** đọc đúng một cột số dấu phẩy ("117,4") nằm dưới phần thông tin máy có tab hoặc dấu chấm phẩy. Bản cũ tách mỗi số thành hai cột mà không báo.

**Bản 1.1.3:** nhận đúng dòng tên cột của file máy đo có phần thông tin phía trên cũng 2 cột như bảng số. Bản cũ có thể vẽ nhầm cột số thứ tự.

**Bản 1.1.2:** đọc được file máy đo, HMI có nhiều dòng thông tin phía trên bảng; file không đọc được thì báo rõ, không giữ kết quả cũ.

**Bản 1.1.1:** đọc đúng một cột số dùng dấu phẩy ("12,02"); báo cáo release đầu ca không còn bỏ sót chỗ hỏng từ thứ tư trở đi.

## 🙏 Cảm ơn người góp ý
Tên ghi theo nick Facebook. Muốn đổi hoặc bỏ tên, nhắn mình là sửa ngay.

| Ai | Đã giúp gì | Bản |
|---|---|---|
| **Thuong Le** | Kiểm độc lập ba lần. Lần một: báo cáo 17 điểm, 11 điểm sửa ở 1.1.5, 6 điểm ở 1.2. Góp ý gom nút xuất, bớt rối giao diện; nhắc tìm ca biên làm app vỡ, nhờ đó sửa thêm 7 chỗ. Kiểm lại 1.2.1: thêm 9 điểm, trong đó 3 chỗ ra số sai, sửa ở 1.2.2. Kiểm an ninh độc lập bản 1.3.0 (có dùng Claude), tìm ra lỗi đọc file hỏng, sửa ở 1.4.1 | 1.1.5, 1.2, 1.2.2, 1.4.1 |
| **Tran Brian** | Phản biện rằng bộ kiểm tự viết thì chưa đủ tin. Nhờ vậy có phần đối chiếu ISO/TR 11462-3 và AIAG MSA 4 | 1.2 |
| **LÒ AI** | Chỉ ra chuyện nhận dòng tiêu đề của file máy đo, từ đó tìm ra lỗi vẽ nhầm cột | 1.1.3 |
| **Người dùng giấu tên** | Chia sẻ góc nhìn chung về bảo mật IT: người dùng cá nhân và nhà máy cần hai cách phát hành khác nhau. Nhờ vậy có bản Offline và trang dành cho IT. Nhắc rằng phần mềm chuyên dụng có logic riêng nên số có thể lệch, từ đó báo cáo Cpk ghi rõ phân bố và cách tính | 1.2, 1.2.1 |
| **Quốc Toản** | File lỗi thì phải xoá kết quả cũ; báo cáo xuất ra cần có giờ tính, phiên bản app, cách tính σ | 1.1.2, 1.2 |
| **Đức** | Chỉ ra nút ngôn ngữ ghi một đằng, màn hình hiện một nẻo | 1.3.0 |
| **Nguyễn Hoàng Nam** | Góp ý biểu đồ cột có thanh sai số kèm ngoặc so sánh, Sankey, và gộp histogram với box plot | 1.4.0 |

### Người làm và các AI cùng làm
| Ai | Phần việc |
|---|---|
| **Hoàng Đào** ([@hoangdaohuy](https://github.com/hoangdaohuy)) | Tác giả: ý tưởng, kiến thức nhà máy, yêu cầu, duyệt từng bản và chịu trách nhiệm |
| **Claude** (Anthropic) | Viết mã, viết bộ kiểm, sửa lỗi |
| **Codex** (OpenAI) | Viết một phần mã, soát công thức |
| **Antigravity** (Google) | Đóng vai người dùng bấm thử, tìm ra lỗi mà các AI khác bỏ sót |

AI có thể sai, nên kết quả vẫn được đối chiếu với SciPy, ISO/TR 11462-3 và AIAG MSA 4 (xem mục Kiểm thử).

Ý tưởng đang xét cho bản sau: xuất theo mẫu báo cáo của công ty (Long Võ), nhận số thẳng từ máy đo (Anthony Nguyen, Nguyễn Trung, Trương Thiên Đỉnh), cho AI agent dùng app (Nguyen Phuc).

## App làm được gì
- Dán số liệu từ Excel là có biểu đồ: biểu đồ kiểm soát, Cpk, Cmk, Gage R&R, độ tin cậy, thiết kế thực nghiệm.
- Báo cáo một trang có kết luận, điều kiện để tin con số và gợi ý việc cần làm.
- Hỏi AI để được gợi ý biểu đồ (tùy chọn, dùng API key của bạn). App chỉ gửi tên cột, kiểu cột, số dòng và câu hỏi, không gửi số đo.
- Số liệu được xử lý ngay trên máy bạn.

## Danh sách đầy đủ: 183 đồ thị, báo cáo và phép phân tích
Bấm vào từng nhóm để xem. 👉 Hoặc đọc [**180+ loại chart là gì — giới thiệu nhanh**](180-loai-chart-la-gi.md): mỗi nhóm dùng để làm gì.

<details><summary><b>Hay dùng</b> (13)</summary>

- Cột
- Đường (line)
- Phân bố (histogram) + Cp/Cpk
- Điểm + đường khớp (scatter + fit)
- Kiểm định t hai mẫu
- Hồi quy nhiều biến
- Hộp (boxplot)
- Pareto
- Tròn (pie)
- ANOVA một yếu tố
- Biểu đồ kiểm soát I-MR
- Báo cáo tổng hợp năng lực quá trình
- Kiểm định khi bình phương (mối liên hệ)

</details>
<details><summary><b>Báo cáo một trang</b> (15)</summary>

- Báo cáo release máy: Cm, Cmk, so các lần chạy
- Báo cáo năng lực quá trình theo tháng: Cpk, Ppk
- Tổng hợp năng lực nhiều đặc tính trên một trang
- Báo cáo release đầu ca
- Báo cáo năng lực thiết bị đo: Cg, Cgk
- Báo cáo Gage R&amp;R (6 hình)
- Báo cáo đánh giá người kiểm (OK / NG)
- Báo cáo thử tuổi thọ (Weibull, so các thiết kế)
- Báo cáo hiệu quả đào tạo (trước / sau)
- Kết luận đạt / không đạt có tính sai số đo (vùng bảo vệ)
- Chuỗi dung sai: xấu nhất so với thống kê (RSS)
- Biểu đồ kiểm soát chấp nhận (dao mòn, đổi lô)
- Báo cáo OEE: thời gian máy mất vào đâu
- Độ ổn định thiết bị đo theo thời gian (cùng mẫu chuẩn)
- Biểu đồ kiểm soát three-way (một lần lấy mẫu đo nhiều vị trí)

</details>
<details><summary><b>Dự án máy mới (ý tưởng → SOP)</b> (9)</summary>

- Cần mấy máy? Tải máy và nhịp takt
- So nhà thầu: chấm điểm có trọng số và điều kiện bắt buộc
- FMEA: rủi ro nào sửa trước khi chốt thiết kế
- Mô phỏng dây chuyền: điểm nghẽn, đệm, máy hỏng
- Chạy thử nghiệm thu (FAT / SAT): dừng máy, MTBF, MTTR, sản lượng
- Theo dõi yêu cầu qua các chặng: spec → FAT → SAT → release
- Việc còn tồn trước khi release (punch list)
- Thay phụ tùng sau bao lâu (chu kỳ bảo trì PM)
- Tổng chi phí sở hữu (TCO): so các nhà thầu

</details>
<details><summary><b>Biểu đồ kiểm soát (SPC)</b> (9)</summary>

- Biểu đồ Xbar-R / Xbar-S
- Biểu đồ trung bình trượt (MA)
- Biểu đồ kiểm soát định tính (thuộc tính) p / np / c / u
- Biểu đồ EWMA
- Biểu đồ kiểm soát loạt ngắn, lô nhỏ nhiều mã hàng (Z-MR / DNOM)
- Biểu đồ tổng tích luỹ (CUSUM)
- Phương án lấy mẫu chấp nhận (AQL / RQL, đường OC)
- Biểu đồ diễn biến, run chart (kiểm tính ngẫu nhiên)
- Biểu đồ xương cá (nhân quả)

</details>
<details><summary><b>Năng lực quá trình (Cp/Cpk, Pp/Ppk)</b> (9)</summary>

- Năng lực quá trình cho số liệu không chuẩn (Box-Cox)
- Đồ thị xác suất chuẩn (Q-Q) + Anderson-Darling
- Năng lực, hiệu năng máy (Cm / Cmk)
- Năng lực quá trình với biến đổi Johnson
- Năng lực theo mức sigma (3σ–6σ), chọn phân bố
- Năng lực theo tháng / kỳ (Cpk, Ppk, Cmk)
- Năng lực khi có nhiều lô (lot / batch): bậc thang, giữa lô / trong lô
- Phiếu xin nhân nhượng (concession) khi Cpk chưa đạt: nhóm xét, trưởng bộ phận duyệt
- Báo cáo năng lực quá trình (Cp, Cpk, Pp, Ppk, PPM)

</details>
<details><summary><b>Phân tích hệ thống đo (MSA, Gage R&amp;R)</b> (7)</summary>

- Nghiên cứu thiết bị đo loại 1, Type 1 (Cg / Cgk)
- Gage R&amp;R (chéo, ANOVA)
- Nghiên cứu thiết bị đo loại 3, Type 3 (nhiều mẫu đo lặp, không có người thao tác)
- Gage R&amp;R lồng (đo phá huỷ)
- Độ tuyến tính và độ chệch của thiết bị đo
- Phân tích đồng thuận đánh giá thuộc tính
- Biểu đồ multi-vari

</details>
<details><summary><b>Đo lường &amp; hiệu chuẩn</b> (5)</summary>

- Ngân sách độ không đảm bảo đo (GUM)
- Số En (phòng đo so chuẩn, có U)
- Điểm z (thử nghiệm thành thạo liên phòng)
- Đường cong hiệu chuẩn và suy ngược giá trị đo
- Ngân sách độ không đảm bảo đo dạng bảng (GUM, có hệ số nhạy)

</details>
<details><summary><b>Kiểm định giả thuyết, ANOVA &amp; hồi quy</b> (24)</summary>

- Kiểm định t một mẫu
- Kiểm định t ghép cặp
- Kiểm định phương sai bằng nhau
- Kiểm định 1 hoặc 2 tỉ lệ
- ANOVA hai yếu tố (có tương tác)
- So nhóm bằng kiểm định phi tham số (Mann-Whitney / Kruskal-Wallis)
- Wilcoxon hạng có dấu (một mẫu hoặc ghép cặp)
- Lực kiểm định (power) và cỡ mẫu
- Thống kê mô tả
- Kiểm định phương sai một mẫu (khi bình phương)
- Kiểm định khi bình phương độ phù hợp
- Ma trận tương quan (Pearson / Spearman)
- Máy tính xác suất
- Khoảng dung sai thống kê (phân bố chuẩn)
- Kiểm định ngoại lai (Grubbs)
- ANOVA đo lặp (cùng đối tượng đo nhiều lần)
- Phân tích hiệp phương sai, ANCOVA (so nhóm, đã hiệu chỉnh theo hiệp biến)
- So trung bình từ số liệu tóm tắt (n, trung bình, SD)
- ANOVA lồng nhau (B nằm trong A), kèm thành phần phương sai
- Hồi quy logistic nhị phân
- ANOVA tổng quát (cho phép không cân bằng)
- Số liệu kèm đường cong tự nhập
- Phân bố có đuôi Pareto
- Cột trung bình kèm thanh sai số và ngoặc so sánh

</details>
<details><summary><b>Thiết kế thực nghiệm / thí nghiệm (DOE)</b> (10)</summary>

- Biểu đồ hiệu ứng chính (DOE)
- Biểu đồ tương tác (DOE)
- DOE: phân tích giai thừa 2 mức
- DOE: tạo bảng thí nghiệm 2 mức
- DOE: mặt đáp ứng (bậc hai)
- DOE: tạo bảng mặt đáp ứng (CCD / Box-Behnken)
- ANOVA kiểu chia ô, ô chính – ô phụ (split-plot)
- DOE: tối ưu nhiều đáp ứng
- Hỗn hợp: tạo bảng thiết kế mạng simplex (simplex lattice)
- Hỗn hợp: phân tích (Scheffé bậc hai)

</details>
<details><summary><b>Độ tin cậy &amp; tuổi thọ (Weibull)</b> (6)</summary>

- Phân tích Weibull (tuổi thọ, độ tin cậy)
- Kế hoạch thử độ tin cậy (đạt/hỏng, cho phép tối đa k mẫu hỏng)
- Tính hệ số gia tốc (Arrhenius / Peck / Coffin-Manson / luỹ thừa)
- Thử tuổi thọ gia tốc (Arrhenius / luỹ thừa nghịch)
- Kiểm định tuần tự theo tỉ số xác suất, SPRT (đạt/hỏng)
- Weibayes (ít hoặc không có mẫu hỏng, biết trước β)

</details>
<details><summary><b>Phân bố xác suất</b> (8)</summary>

- Khớp phân bố vào số liệu
- So mọi phân bố (tìm khớp nhất)
- Đường phân bố (không cần số liệu)
- Mật độ hạt nhân (ksdensity)
- CDF thực nghiệm
- Hỗn hợp Gauss (1 biến)
- Chuẩn / t hai biến
- Mật độ copula

</details>
<details><summary><b>Đường</b> (5)</summary>

- Bậc thang
- Miền (xếp chồng)
- Đường 3D
- Đường tham số 3D
- Đường ẩn f(x,y) = 0

</details>
<details><summary><b>Phân tán &amp; bong bóng</b> (8)</summary>

- Phân tán 3D
- Bong bóng
- Bong bóng 3D
- Biểu đồ bầy ong
- Biểu đồ bầy ong 3D
- Mật độ điểm theo ô (binned scatter)
- Mẫu ô khác 0 (spy)
- Phân tán theo nhóm

</details>
<details><summary><b>Phân bố dữ liệu</b> (15)</summary>

- Histogram hai biến
- Phân tán kèm histogram
- Biểu đồ violin
- Biểu đồ đám mây mưa
- Biểu đồ vành khuyên
- Đám mây chữ
- Đám mây bong bóng
- Bản đồ nhiệt
- Toạ độ song song
- Ma trận phân tán
- Đường cong Andrews
- Hình sao (glyph)
- Biplot (PCA)
- Biểu đồ biến thiên
- Biểu đồ dòng chảy Sankey (từ đâu tới đâu, bao nhiêu)

</details>
<details><summary><b>Dữ liệu rời rạc</b> (6)</summary>

- Cột ngang
- Cột xếp chồng
- Cột 3D
- Cột ngang 3D
- Biểu đồ que
- Que 3D

</details>
<details><summary><b>Toạ độ cực</b> (6)</summary>

- Đường cực
- Phân tán cực
- Bong bóng cực
- Histogram cực
- Biểu đồ la bàn
- Hàm cực r(t)

</details>
<details><summary><b>Đường mức</b> (2)</summary>

- Chỉ đường mức
- Đường mức của hàm số

</details>
<details><summary><b>Trường vectơ</b> (3)</summary>

- Trường mũi tên
- Biểu đồ lông chim
- Mũi tên 3D

</details>
<details><summary><b>Mặt &amp; lưới</b> (12)</summary>

- Mặt kèm đường mức đáy
- Mặt có chiếu sáng
- Lưới
- Lưới kèm đường mức đáy
- Lưới có rèm
- Thác nước
- Dải ruy băng
- Đường mức 3D
- Màu giả (pcolor)
- Mặt của hàm số
- Lưới của hàm số
- Mặt ẩn f(x,y,z) = 0

</details>
<details><summary><b>Khối &amp; dòng chảy</b> (4)</summary>

- Biểu đồ hình nón
- Ống dòng
- Đường dòng (trường 2D)
- Lát cắt khối

</details>
<details><summary><b>Ảnh &amp; chuyển động</b> (3)</summary>

- Ma trận dạng ảnh
- Sao chổi / đường động
- Sao chổi 3D

</details>
<details><summary><b>Đồ thị khác</b> (4)</summary>

- Đường mức (contour)
- Mặt 3D (surf)
- Phổ tần số (FFT)
- Hàm số y = f(x)

</details>

## Ảnh báo cáo mẫu
| Năng lực quá trình | Gage R&R | Three-way |
|---|---|---|
| ![Năng lực quá trình](anh/15-bao-cao-cpk.png) | ![Gage R&R](anh/17-gage-rr.png) | ![Three-way](anh/24-three-way.png) |

Mọi số liệu, tên người, tên máy trong video và ảnh là giả định.

## Lưu ý
Đây là bản demo, còn nhiều thiếu sót. Tài liệu tham khảo lấy từ nguồn công khai, có dùng AI để tổng hợp và viết code. Hãy đối chiếu kết quả trước khi dùng để ra quyết định chất lượng. App chưa được tổ chức nào chứng nhận.

© 2026 Hoàng Đào. Miễn phí sử dụng; không sửa, bán hoặc phát tán lại, xem [LICENSE](LICENSE). Muốn chia sẻ, hãy gửi link trang này.
