# Vẽ Thống Kê · SPC Tracker (bản demo)

Công cụ vẽ biểu đồ và thống kê chất lượng, làm dưới góc nhìn của một process engineer làm việc với SPC và IATF 16949. Mở bằng Google Chrome, không cần cài đặt.

*A free demo tool for SPC charts and quality statistics, made by a process engineer. [Free download](https://github.com/hoangdaohuy/SPC-Tracker/releases/latest/download/SPC-Tracker-1file.html), opens in Google Chrome. Videos are in Vietnamese.*

## ⬇️ Tải app miễn phí
### [Bấm vào đây để tải](https://github.com/hoangdaohuy/SPC-Tracker/releases/latest/download/SPC-Tracker-1file.html)
1. Tải file `SPC-Tracker-1file.html` về máy tính.
2. Bấm đúp để mở bằng Google Chrome. Không cần cài đặt, không cần tài khoản.
3. Bấm **Dùng số liệu mẫu** để xem thử, hoặc dán bảng số liệu từ Excel.

**Thích có bản cài đặt?** [Tải SPC-Tracker-Setup.exe](https://github.com/hoangdaohuy/SPC-Tracker/releases/latest/download/SPC-Tracker-Setup.exe) (Windows, 3,7 MB): có biểu tượng trên màn hình, không cần quyền quản trị. File chưa có chữ ký số nên Windows có thể cảnh báo, khi đó bấm **More info**, rồi **Run anyway**.

Mỗi bản dùng được 99 ngày từ ngày phát hành (bản này đến hết 09/04/2027), sau đó tải bản mới miễn phí. Góp ý bằng nút 💬 trong app. [Xem các bản phát hành](https://github.com/hoangdaohuy/SPC-Tracker/releases).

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

| Câu hỏi | Kết quả ngày 31/12/2026 |
|---|---|
| Đổi số liệu theo quy luật thì kết quả có đổi đúng không? | **11.610.404** phép so trên 360.000 bộ số khác nhau, sai 0 |
| Tính có đúng không? | **37/39** giá trị NIST chứng nhận đúng từ 6 chữ số; 2 giá trị còn lại đúng khoảng 3 chữ số, ở bộ khó nhất |
| Bộ kiểm có bắt được lỗi không? | Phán đúng **257/259** ở 12 hàm SPC cốt lõi: lọt 2/129 mã lỗi, báo oan 0/130 mã tốt |
| Giao diện có dùng được không? | **238/238** việc của người dùng giả lập |

**Còn yếu:** ở các hàm ngoài 12 hàm cốt lõi (Weibull, đọc file, xuất code Python...), bộ kiểm bắt 256/285 lỗi cố ý (90%), báo oan 0/150. Đề kiểm và bộ kiểm cùng do một AI viết, chưa có bên thứ ba soát.

## 🆕 Có gì mới
**Bản 1.1.5 (01/01/2027), đang phát hành:** sửa các chỗ ra số sai: một cột số có dấu ngăn hàng nghìn ("1,234.5") bị cắt đôi, số lớn dao động nhỏ hiện UCL/LCL giống nhau, chu kỳ máy quên thời gian đổi mã, gõ 0.9 thay cho 90%, Wilcoxon ghép cặp, báo động oan khi điểm nằm đúng đường trung bình. Phần lớn nhờ một bạn trên Facebook kiểm và gửi báo cáo. Nên cập nhật.

**Bản 1.1.4:** đọc đúng một cột số dấu phẩy ("117,4") nằm dưới phần thông tin máy có tab hoặc dấu chấm phẩy. Bản cũ tách mỗi số thành hai cột mà không báo.

**Bản 1.1.3:** nhận đúng dòng tên cột của file máy đo có phần thông tin phía trên cũng 2 cột như bảng số. Bản cũ có thể vẽ nhầm cột số thứ tự.

**Bản 1.1.2:** đọc được file máy đo, HMI có nhiều dòng thông tin phía trên bảng; file không đọc được thì báo rõ, không giữ kết quả cũ.

**Bản 1.1.1:** đọc đúng một cột số dùng dấu phẩy ("12,02"); báo cáo release đầu ca không còn bỏ sót chỗ hỏng từ thứ tư trở đi.

**Bản 1.2, đang kiểm thử, sắp phát hành:**
- Trang bị tải lại đột ngột: bấm một nút để khôi phục số liệu đang làm. Số liệu chỉ nằm trong thẻ trình duyệt của bạn, đóng thẻ là hết.
- File CSV từ màn hình máy (HMI) có hàng thiếu hoặc thừa ô: cảnh báo số có thể đã dồn sang sai cột, kèm số dòng.
- Cảnh báo khi chọn nhầm: X và Y trùng cột, trung bình nằm ngoài LSL/USL, quên cột số lượng khi kiểm định khi bình phương, chọn sai cột đáp ứng.
- "Điểm ngoài giới hạn" ghi rõ bao nhiêu điểm và là điểm số mấy.
- Thông báo lỗi nêu tên cột và cách sửa.

## App làm được gì
- Dán số liệu từ Excel là có biểu đồ: biểu đồ kiểm soát, Cpk, Cmk, Gage R&R, độ tin cậy, thiết kế thực nghiệm.
- Báo cáo một trang có kết luận, điều kiện để tin con số và gợi ý việc cần làm.
- Hỏi AI để được gợi ý biểu đồ (tùy chọn, dùng API key của bạn). App chỉ gửi tên cột, kiểu cột, số dòng và câu hỏi, không gửi số đo.
- Số liệu được xử lý ngay trên máy bạn.

## Danh sách đầy đủ: 181 đồ thị, báo cáo và phép phân tích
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
<details><summary><b>Kiểm định giả thuyết, ANOVA &amp; hồi quy</b> (23)</summary>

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
<details><summary><b>Phân bố dữ liệu</b> (14)</summary>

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
