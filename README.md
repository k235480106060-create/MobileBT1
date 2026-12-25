# 📱 Báo Cáo Bài Tập Về Nhà: Tìm Hiểu & Xây Dựng Ứng Dụng Android Với MIT App Inventor

| Thông tin | Chi tiết |
| :--- | :--- |
| **Họ và tên sinh viên** | **Nguyễn Văn Sang** |
| **Mã số sinh viên** | `K235480106060` |
| **Học phần** | Phát triển ứng dụng trên thiết bị di động |
| **Đề tài thực hành** | Ứng dụng 3 màn hình **Tính Chu Vi & Diện Tích Hình Chữ Nhật** (`ChuViDienTichHCN`) |
| **Công cụ sử dụng** | MIT App Inventor 2, Máy ảo Android (LDPlayer) & Điện thoại Android thật |

---

## 📋 ĐỀ BÀI & YÊU CẦU GỐC

> **Bài tập về nhà:**
> 1. **Trình bày hiểu biết của em về MIT App Inventor.**
> 2. **Sử dụng MIT App Inventor để tạo 1 app:**
>    - Có **3 màn hình**:
>      - **1/** Có màn hình **thông báo bài toán**, **2 nút bấm**: nút *vào giải toán* và nút *xem info tác giả*.
>      - **2/** Có màn hình **thông báo về thông tin tác giả**.
>      - **3/** Màn hình nhập được **input** của bài toán, **nút giải**, phần **output** của bài toán.
>
> **Yêu cầu trọng tâm & Thực nghiệm triển khai:**
> - Chọn **bài toán siêu dễ**; cốt lõi là **hiểu công cụ** và **trình bày theo kiểu hướng dẫn để người khác đọc vào thấy công cụ này dễ sử dụng (easy)**.
> - Khi xuất kết quả được **file `.APK`** ⇒ làm gì với nó? Được **mã `QR`** ⇒ làm gì với nó?
> - **Cài đặt phần mềm chạy mô phỏng được `.APK`**: cài file `.APK` vào máy ảo này để kiểm thử.
> - **Cài đặt trên điện thoại thật Android**.
> - **Sử dụng thành quả vừa cài đặt**: trực tiếp tương tác với giao diện ⇒ nhận về kết quả ⇒ **đánh giá kết quả**.

### Bảng đối chiếu mức độ hoàn thành yêu cầu đề bài

| STT | Hạng mục yêu cầu trong đề bài | Trạng thái | Mục trình bày trong báo cáo |
| :-: | :--- | :-: | :--- |
| 1 | Trình bày hiểu biết về MIT App Inventor theo phong cách hướng dẫn dễ hiểu | ✅ Hoàn thành | [Phần 1](#phần-1-tìm-hiểu-về-mit-app-inventor-hướng-dẫn-dễ-hiểu-cho-người-mới) |
| 2 | Lựa chọn bài toán siêu dễ & Thiết kế luồng điều hướng 3 màn hình | ✅ Hoàn thành | [Mục 2.1](#21-lựa-chọn-bài-toán-siêu-dễ-và-sơ-đồ-3-màn-hình) |
| 3 | Màn hình 1 (`Screen1`): Thông báo bài toán + 2 nút bấm điều hướng | ✅ Hoàn thành | [Mục 2.2](#22-xây-dựng-màn-hình-1-screen1--thông-báo-bài-toán--điều-hướng) |
| 4 | Màn hình 2 (`Screen2`): Hiển thị đầy đủ thông tin tác giả | ✅ Hoàn thành | [Mục 2.3](#23-xây-dựng-màn-hình-2-screen2--thông-tin-tác-giả) |
| 5 | Màn hình 3 (`Screen3`): Ô nhập `Input`, nút `Giải`, vùng hiển thị `Output` | ✅ Hoàn thành | [Mục 2.4](#24-xây-dựng-màn-hình-3-screen3--nhập-input-nút-giải--xuất-output) |
| 6 | Giải thích bản chất và cách dùng **file `.APK`** & **mã `QR`** sau khi Build | ✅ Hoàn thành | [Phần 3](#phần-3-xuất-kết-quả-file-apk-làm-gì-với-nó-mã-qr-làm-gì-với-nó) |
| 7 | Cài đặt mô phỏng `.APK` trên máy ảo Android & cài trên điện thoại thật | ✅ Hoàn thành | [Phần 4](#phần-4-cài-đặt-ứng-dụng-trên-máy-ảo-android-và-điện-thoại-android-thật) |
| 8 | Tương tác trực tiếp với giao diện, kiểm thử và đánh giá kết quả | ✅ Hoàn thành | [Phần 5](#phần-5-sử-dụng-thành-quả-tương-tác-thực-tế-và-đánh-giá-kết-quả) |

---

## PHẦN 1. TÌM HIỂU VỀ MIT APP INVENTOR (Hướng dẫn dễ hiểu cho người mới)

### 1.1. MIT App Inventor là gì?
**MIT App Inventor** (truy cập miễn phí tại [https://ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu)) là nền tảng lập trình ứng dụng di động trực quan chạy hoàn toàn trên trình duyệt web (*Cloud-based Visual Programming*). Công cụ này ban đầu do **Google** phát triển năm 2010 và hiện được duy trì, phát triển bởi **Viện Công nghệ Massachusetts (MIT)**.

Điểm đặc biệt nhất của MIT App Inventor là giúp **người chưa từng viết code vẫn tự làm được một ứng dụng Android hoàn chỉnh chỉ trong 15–20 phút** thông qua thao tác **kéo – thả** và **lắp ghép khối lệnh**.

### 1.2. Vì sao MIT App Inventor cực kỳ dễ sử dụng ("Easy")?
So với lập trình Android truyền thống (phải cài Android Studio nặng hàng chục GB, viết Java/Kotlin dễ sai dấu `;`, ngoặc `{}`), MIT App Inventor biến mọi thứ thành trải nghiệm trực quan:

1. **Chạy ngay trên web, không cần cài đặt:** Chỉ cần mở Chrome/Edge, đăng nhập tài khoản Google là có thể thiết kế app và lưu tự động trên đám mây.
2. **Thiết kế giao diện kiểu Kéo – Thả (WYSIWYG):** Muốn thêm chữ (`Label`), ô nhập (`TextBox`) hay nút bấm (`Button`), bạn chỉ việc kéo thả vào mô hình chiếc điện thoại ở giữa màn hình và thấy ngay kết quả hiển thị.
3. **Lập trình bằng mảnh ghép Lego (`Blocks`):** Không cần gõ lệnh bằng tay. Các câu lệnh là những khối màu có khớp nối; **nếu hai khối không hợp kiểu dữ liệu thì chúng không thể ghép vào nhau**, giúp loại bỏ hoàn toàn lỗi cú pháp (*Syntax Error*).

```mermaid
flowchart LR
    A["1. Truy cập Web\nai2.appinventor.mit.edu\n(Đăng nhập Google)"] --> B["2. Chế độ DESIGNER\nKéo - thả nút bấm, ô nhập\nđể vẽ giao diện"]
    B --> C["3. Chế độ BLOCKS\nGhép các khối lệnh màu sắc\nnhư xếp hình Lego"]
    C --> D["4. Chọn menu BUILD\nXuất File .APK & Mã QR\ncài lên Máy ảo / Điện thoại"]
```

### 1.3. Hướng dẫn làm quen giao diện trong 2 phút: Chỉ cần nhớ 2 chế độ!
Ở góc trên cùng bên phải của MIT App Inventor có 2 nút chuyển đổi quan trọng nhất: **`Designer`** và **`Blocks`**.

> 💡 **Mẹo nhớ nhanh:**
> - **`Designer`** giống như *bày trí nội thất và gắn công tắc đèn* lên tường.
> - **`Blocks`** giống như *đi dây điện phía sau* để quy định bấm công tắc nào thì đèn nào sáng.

#### A. Chế độ `Designer` (Thiết kế giao diện)
Gồm 4 cột từ trái sang phải:
- **`Palette` (Cột trái):** Kho linh kiện có sẵn như `Button` (nút bấm), `Label` (nhãn chữ), `TextBox` (ô nhập liệu), `VerticalArrangement` (khung xếp dọc).
- **`Viewer` (Giữa):** Màn hình điện thoại mô phỏng nơi bạn thả và sắp xếp các linh kiện.
- **`Components` (Cột kế phải):** Danh sách các linh kiện đã dùng trên màn hình, cho phép nhấn **`Rename`** để đặt tên gợi nhớ (ví dụ: `btnGiai`, `txtChieuDai`, `lblKetQua`).
- **`Properties` (Cột ngoài cùng bên phải):** Chỉnh màu nền (`BackgroundColor`), cỡ chữ (`FontSize`), in đậm (`FontBold`), độ rộng (`Width: Fill parent`), nội dung chữ (`Text`), gợi ý nhập (`Hint`)...

#### B. Chế độ `Blocks` (Lắp ghép logic xử lý)
Các khối lệnh được phân theo màu sắc rất dễ tìm:
- 🟨 **Vàng nâu (`Events`):** Bắt sự kiện người dùng bấm nút, ví dụ `when btnGiai.Click do`.
- 🟧 **Cam (`Control`):** Rẽ nhánh `if / then / else`, mở màn hình `open another screen`, đóng màn hình `close screen`.
- 🟩 **Xanh lá tươi (`Logic`):** Phép toán logic `and`, `or`, `not`.
- 🟦 **Xanh dương (`Math`):** So sánh số (`=`, `<=`), cộng `+`, nhân `*`, kiểm tra có phải số hay không `is number?`.
- 🟪 **Hồng đậm (`Text`):** Chuỗi văn bản `"..."`, ghép nhiều đoạn chữ và số lại với nhau (`join`).
- 🌲 **Xanh lá đậm (`set ... to` / lấy `.Text`):** Đọc dữ liệu từ `TextBox` hoặc gán kết quả ra `Label`.

---

## PHẦN 2. THỰC HÀNH XÂY DỰNG ỨNG DỤNG 3 MÀN HÌNH TRÊN MIT APP INVENTOR

### 2.1. Lựa chọn "bài toán siêu dễ" và Sơ đồ 3 màn hình

#### A. Bài toán lựa chọn: Tính Chu Vi và Diện Tích Hình Chữ Nhật
- **Input:** Chiều dài `a` và Chiều rộng `b` nhập từ bàn phím.
- **Công thức & Biện luận:**
  - Nếu bỏ trống hoặc nhập ký tự không phải số → Thông báo: `"Vui lòng nhập đầy đủ số hợp lệ cho chiều dài và chiều rộng!"`.
  - Nếu `a <= 0` hoặc `b <= 0` → Thông báo: `"Chiều dài và chiều rộng phải lớn hơn 0!"`.
  - Nếu `a > 0` và `b > 0` → Tính và hiển thị:
    - **Chu vi:** $P = 2 \times (a + b)$
    - **Diện tích:** $S = a \times b$
- **Lý do lựa chọn:** Công thức đơn giản, ai cũng biết nên người đọc dễ dàng tập trung hoàn toàn vào việc hiểu cách tạo giao diện, chuyển màn hình và ghép khối lệnh trên MIT App Inventor, đồng thời vẫn có đủ các tình huống kiểm thử (nhập đúng, nhập số thập phân, nhập số âm/0, bỏ trống).

#### B. Sơ đồ luồng điều hướng 3 màn hình

```mermaid
flowchart TD
    S1["Screen1: Màn hình chính\n- Thông báo đề bài tính Chu vi & Diện tích HCN\n- Nút 'Vào giải toán'\n- Nút 'Xem thông tin tác giả'"]
    S2["Screen2: Thông tin tác giả\n- Họ tên: Nguyễn Văn Sang\n- MSSV: K235480106060\n- Nút 'Quay lại màn hình chính'"]
    S3["Screen3: Giải bài toán\n- Input: txtChieuDai (a), txtChieuRong (b)\n- Nút 'Giải bài toán' & 'Nhập lại'\n- Output: lblKetQua\n- Nút 'Quay lại màn hình chính'"]

    S1 -- "open another screen ('Screen2')" --> S2
    S1 -- "open another screen ('Screen3')" --> S3
    S2 -- "close screen" --> S1
    S3 -- "close screen" --> S1
```

---

### 2.2. Xây dựng Màn hình 1 (`Screen1` – Thông báo bài toán & Điều hướng)

#### Bước 1: Thiết kế giao diện (`Designer`) trên `Screen1`
Tạo dự án mới tên `ChuViDienTichHCN`. Trên `Screen1`, thiết lập `AlignHorizontal = Center (3)`, `BackgroundColor = Light Gray`, `Title = "Ứng dụng giải toán"`, sau đó kéo thả các thành phần:

| Thành phần (`Palette`) | Tên đặt lại (`Components`) | Thuộc tính chính (`Properties`) | Chức năng |
| :--- | :--- | :--- | :--- |
| `VerticalArrangement` | `VerticalArrangement1` | `BackgroundColor`: `White`, `Width`: `Fill parent`, `AlignHorizontal`: `Center` | Khung thẻ trắng chứa thông báo bài toán |
| `Label` *(trong khung)* | `lblTieuDe` | `Text`: `"Tính Chu Vi & Diện Tích Hình Chữ Nhật"`, `FontBold`: ✓, `FontSize`: `20` | Tiêu đề bài toán |
| `Label` *(trong khung)* | `lblMoTa` | `Text`: `"Đề bài: Nhập chiều dài (a) và chiều rộng (b) của hình chữ nhật (a, b > 0) để tính Chu vi = 2 × (a + b) và Diện tích = a × b."`, `Width`: `Fill parent`, `TextAlignment`: `center` | Mô tả đề bài |
| `Button` | `btnVaoGiaiToan` | `Text`: `"Vào giải toán"`, `BackgroundColor`: `Blue`, `TextColor`: `White`, `Shape`: `rounded`, `Width`: `Fill parent` | Chuyển sang màn hình giải toán (`Screen3`) |
| `Button` | `btnXemTacGia` | `Text`: `"Xem thông tin tác giả"`, `BackgroundColor`: `White`, `Shape`: `rounded`, `Width`: `Fill parent` | Chuyển sang màn hình tác giả (`Screen2`) |

<p align="center">
  <img src="./Image/01_Screen1_Designer.jpg" alt="Hình 1: Thiết kế giao diện Designer của Screen1 trên MIT App Inventor" width="880" />
  <br />
  <em>Hình 1: Giao diện chế độ Designer của Màn hình 1 (Screen1 – Trang chủ thông báo bài toán).</em>
</p>

#### Bước 2: Lắp ghép khối lệnh (`Blocks`) cho `Screen1`
- `when btnVaoGiaiToan.Click do` → `open another screen screenName ("Screen3")`
- `when btnXemTacGia.Click do` → `open another screen screenName ("Screen2")`

<p align="center">
  <img src="./Image/02_Screen1_Blocks.jpg" alt="Hình 2: Khối lệnh Blocks điều hướng trên Screen1" width="880" />
  <br />
  <em>Hình 2: Khối lệnh Blocks điều hướng từ Screen1 sang Screen2 và Screen3 (0 lỗi, 0 cảnh báo).</em>
</p>

---

### 2.3. Xây dựng Màn hình 2 (`Screen2` – Thông tin tác giả)

#### Bước 1: Thiết kế giao diện (`Designer`) trên `Screen2`
Nhấn **`Add Screen...`** để tạo `Screen2` (`Title = "Thông tin tác giả"`, `BackgroundColor = Light Gray`). Đặt một `VerticalArrangement1` nền trắng (`Width = Fill parent`) chứa 5 `Label` thông tin sinh viên và nút `btnQuayLai` ở dưới:

- `Label1`: `"THÔNG TIN TÁC GIẢ"` (in đậm, cỡ chữ 20, căn giữa)
- `Label2`: `"Họ và tên: Nguyễn Văn Sang"`
- `Label3`: `"MSSV: K235480106060"`
- `Label4`: `"Học phần: Phát triển ứng dụng trên thiết bị di động"`
- `Label5`: `"Đề tài: Tính chu vi & diện tích hình chữ nhật"`
- `btnQuayLai`: `"Quay lại màn hình chính"`

<p align="center">
  <img src="./Image/03_Screen2_Designer.jpg" alt="Hình 3: Thiết kế giao diện Designer của Screen2 Thông tin tác giả" width="880" />
  <br />
  <em>Hình 3: Giao diện chế độ Designer của Màn hình 2 (Screen2 – Thông tin tác giả).</em>
</p>

#### Bước 2: Lắp ghép khối lệnh (`Blocks`) cho `Screen2`
- `when btnQuayLai.Click do` → **`close screen`**

> 📌 **Lưu ý kỹ thuật quan trọng:**
> Khi quay từ `Screen2` hoặc `Screen3` về `Screen1`, ta dùng **`close screen`** thay vì gọi lại `open another screen ("Screen1")`. Việc dùng `close screen` sẽ đóng màn hình phụ hiện tại và trả về đúng `Screen1` ban đầu trong ngăn xếp (*Back Stack*), tránh tạo nhiều bản sao `Screen1` gây tốn RAM.

<p align="center">
  <img src="./Image/04_Screen2_Blocks.jpg" alt="Hình 4: Khối lệnh Blocks đóng màn hình trên Screen2" width="880" />
  <br />
  <em>Hình 4: Khối lệnh close screen trên Màn hình 2 giúp giải phóng màn hình phụ và quay về Screen1 an toàn.</em>
</p>

---

### 2.4. Xây dựng Màn hình 3 (`Screen3` – Nhập Input, Nút Giải & Xuất Output)

#### Bước 1: Thiết kế giao diện (`Designer`) trên `Screen3`
Nhấn **`Add Screen...`** tạo `Screen3` (`Title = "Tính chu vi & diện tích HCN"`), bố trí các thành phần:

| Thành phần (`Palette`) | Tên đặt lại (`Components`) | Thuộc tính chính (`Properties`) | Vai trò |
| :--- | :--- | :--- | :--- |
| `Label` | `Label1` | `Text`: `"Hình chữ nhật (chiều dài a, chiều rộng b)"`, `FontBold`: ✓, `FontSize`: `18` | Tiêu đề hướng dẫn |
| `TextBox` | `txtChieuDai` | `Hint`: `"Nhập chiều dài a (ví dụ: 5)"`, `Width`: `Fill parent`, `FontSize`: `16` | **Input** chiều dài `a` |
| `TextBox` | `txtChieuRong` | `Hint`: `"Nhập chiều rộng b (ví dụ: 3)"`, `Width`: `Fill parent`, `FontSize`: `16` | **Input** chiều rộng `b` |
| `Button` | `btnGiai` | `Text`: `"Giải bài toán"`, `BackgroundColor`: `Blue`, `TextColor`: `White`, `Shape`: `rounded`, `Width`: `Fill parent` | **Nút Giải** bài toán |
| `Label` *(trong `VerticalArrangement2`)* | `lblKetQua` | `Text`: `"Kết quả sẽ hiển thị tại đây"`, `FontBold`: ✓, `FontSize`: `17`, `Width`: `Fill parent` | **Output** hiển thị Chu vi & Diện tích |
| `Button` | `btnXoa` | `Text`: `"Nhập lại"`, `BackgroundColor`: `White`, `Shape`: `rounded`, `Width`: `Fill parent` | Xóa nhanh dữ liệu cũ |
| `Button` | `btnQuayLai` | `Text`: `"Quay lại màn hình chính"`, `BackgroundColor`: `White`, `Shape`: `rounded`, `Width`: `Fill parent` | Quay về `Screen1` |

<p align="center">
  <img src="./Image/05_Screen3_Designer.jpg" alt="Hình 5: Thiết kế giao diện Designer của Screen3" width="880" />
  <br />
  <em>Hình 5: Giao diện chế độ Designer của Màn hình 3 (Screen3 – Nhập Input, Nút Giải và vùng Output).</em>
</p>

#### Bước 2: Lắp ghép khối lệnh (`Blocks`) cho `Screen3`
1. **Sự kiện `when btnGiai.Click do`:**
   - **Nhánh `if`:** Kiểm tra `not (is number? txtChieuDai.Text) or not (is number? txtChieuRong.Text)`
     → Gán `lblKetQua.Text = "Vui lòng nhập đầy đủ số hợp lệ cho chiều dài và chiều rộng!"`.
   - **Nhánh `else if`:** Kiểm tra `(txtChieuDai.Text <= 0) or (txtChieuRong.Text <= 0)`
     → Gán `lblKetQua.Text = "Chiều dài và chiều rộng phải lớn hơn 0!"`.
   - **Nhánh `else`:** Dùng khối `join` ghép 4 phần:
     `"Chu vi = "` + `2 * (txtChieuDai.Text + txtChieuRong.Text)` + `" | Diện tích = "` + `(txtChieuDai.Text * txtChieuRong.Text)`
     và gán vào `lblKetQua.Text`.
2. **Sự kiện `when btnXoa.Click do`:** Đặt `txtChieuDai.Text = ""`, `txtChieuRong.Text = ""`, và đưa `lblKetQua.Text` về `"Kết quả sẽ hiển thị tại đây"`.
3. **Sự kiện `when btnQuayLai.Click do`:** Thực thi `close screen`.

<p align="center">
  <img src="./Image/06_Screen3_Blocks.jpg" alt="Hình 6: Toàn bộ khối lệnh Blocks giải bài toán trên Screen3" width="880" />
  <br />
  <em>Hình 6: Toàn bộ khối lệnh Blocks xử lý thuật toán tính Chu vi & Diện tích trên Screen3 (0 lỗi, 0 cảnh báo).</em>
</p>

---

## PHẦN 3. XUẤT KẾT QUẢ: FILE `.APK` LÀM GÌ VỚI NÓ? MÃ `QR` LÀM GÌ VỚI NÓ?

Trên thanh menu trên cùng của MIT App Inventor, chọn **`Build` → `Android App (.apk)`**. Máy chủ đám mây tiến hành biên dịch toàn bộ giao diện và khối lệnh, sau đó trả về hộp thoại gồm **nút tải `Download .apk now`** và **một mã `QR`**:

<p align="center">
  <img src="./Image/07_Build_APK_QR.jpg" alt="Hình 7: Kết quả Build xuất ra nút tải file APK và Mã QR" width="880" />
  <br />
  <em>Hình 7: Hộp thoại kết quả sau khi nhấn Build → Android App (.apk) với nút tải file .APK và mã QR cài đặt.</em>
</p>

### 3.1. Khi xuất được File `.APK` ⇒ Làm gì với nó?
- **Bản chất:** File `.apk` (*Android Package Kit*, ví dụ `ChuViDienTichHCN.apk`) là **tệp tin cài đặt ứng dụng hoàn chỉnh** của hệ điều hành Android (tương tự file `.exe` trên Windows).
- **Cách sử dụng file `.APK`:**
  1. **Cài vào phần mềm giả lập Android (máy ảo) trên PC:** Tải file `.apk` về máy tính rồi kéo thả vào LDPlayer / BlueStacks / NoxPlayer để chạy kiểm thử ngay trên Windows.
  2. **Lưu trữ & chia sẻ lâu dài:** File `.apk` đã tải về có thể lưu trên máy tính, Google Drive, nộp kèm trên GitHub hoặc gửi qua Zalo/Email cho người khác cài đặt offline bất kỳ lúc nào.
  3. **Chép sang điện thoại thật bằng cáp USB:** Copy file `.apk` vào bộ nhớ điện thoại rồi chạm mở để cài đặt thủ công khi không dùng camera quét QR.

### 3.2. Khi xuất được Mã `QR` ⇒ Làm gì với nó?
- **Bản chất:** Mã `QR` ở bước `Build` là mã vạch 2 chiều chứa **đường link tải trực tiếp** file `.apk` đang lưu tạm trên máy chủ MIT.
- **Cách sử dụng Mã `QR`:**
  1. **Cài đặt không dây nhanh lên điện thoại Android thật:** Mở Camera mặc định / Google Lens / Zalo / *MIT AI2 Companion* trên điện thoại, quét mã QR trên màn hình máy tính → điện thoại tự tải file `.apk` về và cài đặt mà không cần cắm dây cáp.
  2. **Lưu ý thời hạn 2 giờ:** MIT ghi chú *"This link and barcode are only valid for 2 hours"* — mã QR này **chỉ có hiệu lực trong 2 tiếng** kể từ lúc Build. Quá 2 tiếng nếu muốn quét lại phải nhấn `Build` lại, còn file `.apk` đã tải về máy tính thì dùng được vĩnh viễn.

### 3.3. Phân biệt 2 loại Mã QR trong MIT App Inventor

| Tiêu chí | Mã QR ở `Connect → AI Companion` | Mã QR ở `Build → Android App (.apk)` |
| :--- | :--- | :--- |
| **Mục đích** | Xem thử trực tiếp (*Live Testing*) khi đang sửa giao diện/khối lệnh | Tải bộ cài `.apk` hoàn chỉnh để cài thành app thật |
| **Kết nối mạng** | Cần giữ kết nối liên tục giữa web và điện thoại; tắt web là app ngắt | Chỉ cần mạng lúc tải; cài xong **chạy 100% offline** |
| **Icon trên điện thoại** | Không tạo icon ứng dụng riêng | Tạo icon ứng dụng độc lập trên màn hình chính Android |

---

## PHẦN 4. CÀI ĐẶT ỨNG DỤNG TRÊN MÁY ÁO ANDROID VÀ ĐIỆN THOẠI ANDROID THẬT

### 4.1. Cài đặt và chạy mô phỏng `.APK` trên Máy ảo Android (`LDPlayer`)
1. **Bước 1:** Tải và cài đặt phần mềm giả lập **LDPlayer** (hoặc BlueStacks) trên máy tính Windows, mở máy ảo đợi khởi động vào màn hình chính Android.
2. **Bước 2:** Nạp file `ChuViDienTichHCN.apk` vào máy ảo bằng 1 trong 2 cách:
   - *Cách 1:* Kéo thả trực tiếp file `.apk` từ File Explorer vào màn hình của LDPlayer.
   - *Cách 2:* Bấm biểu tượng **`APK`** (phím tắt `Ctrl + 3`) ở thanh công cụ bên phải LDPlayer → chọn file `ChuViDienTichHCN.apk`.
3. **Bước 3:** Chờ vài giây để hệ thống tự cài đặt. Khi biểu tượng **`ChuViDienTichHCN`** xuất hiện trên màn hình chính máy ảo, nhấn vào để chạy và kiểm thử toàn bộ 3 màn hình bằng chuột và bàn phím.

### 4.2. Cài đặt trên Điện thoại thật Android
1. **Bước 1 – Quét QR hoặc mở file `.apk`:** Quét mã QR từ hộp thoại `Build` (hoặc chép file `ChuViDienTichHCN.apk` sang điện thoại) → chọn **Tải xuống (*Download anyway*)**.
2. **Bước 2 – Cấp quyền cài ứng dụng ngoài CH Play:**
   - Khi mở file `.apk`, nếu Android yêu cầu quyền, vào **Cài đặt (*Settings*)** → bật **Cho phép từ nguồn này (*Allow from this source*)**.
   - Nếu **Google Play Protect** hiện cảnh báo *"Ứng dụng không xác định"* (do app tự build bằng chữ ký mặc định của MIT App Inventor, chưa phát hành lên CH Play) → chọn **Chi tiết thêm (*More details*)** → bấm **Vẫn cài đặt (*Install anyway*)**.
3. **Bước 3 – Hoàn tất:** Khi có thông báo *"Đã cài đặt ứng dụng"*, nhấn **Mở (*Open*)** để sử dụng trực tiếp trên điện thoại.

---

## PHẦN 5. SỬ DỤNG THÀNH QUẢ, TƯƠNG TÁC THỰC TẾ VÀ ĐÁNH GIÁ KẾT QUẢ

### 5.1. Kiểm thử tương tác trực tiếp (Test Cases)

Sau khi cài đặt thành công ứng dụng `ChuViDienTichHCN` trên máy ảo LDPlayer và điện thoại Android thật, tiến hành tương tác trực tiếp qua các kịch bản sau:

| Mã TC | Thao tác tương tác trên giao diện | Dữ liệu Input | Kết quả kỳ vọng | Kết quả thực tế nhận về (Output) | Kết luận |
| :-: | :--- | :--- | :--- | :--- | :-: |
| **TC01** | Tại `Screen1`, bấm **"Xem thông tin tác giả"** | *(Không có)* | Mở `Screen2`, hiển thị đúng tên **Nguyễn Văn Sang** và MSSV **K235480106060** | Mở `Screen2` tức thì, hiển thị đầy đủ thông tin sinh viên | **Đạt** |
| **TC02** | Tại `Screen2`, bấm **"Quay lại màn hình chính"** | *(Không có)* | Đóng `Screen2` (`close screen`), trở về `Screen1` | Trở về `Screen1` mượt mà | **Đạt** |
| **TC03** | Tại `Screen1`, bấm **"Vào giải toán"** | *(Không có)* | Mở `Screen3` với 2 ô nhập `a`, `b`, nút Giải và vùng Output | Mở đúng `Screen3`, bố cục rõ ràng, dễ nhìn | **Đạt** |
| **TC04** | Bỏ trống ô nhập (hoặc nhập chữ `"abc"`) rồi bấm **"Giải bài toán"** | `a = ""`, `b = ""` | Không bị văng app, hiện thông báo nhắc nhập số hợp lệ | Hiển thị: `"Vui lòng nhập đầy đủ số hợp lệ cho chiều dài và chiều rộng!"` | **Đạt** |
| **TC05** | Nhập cạnh bằng `0` hoặc số âm rồi bấm **"Giải bài toán"** | `a = -3`, `b = 5` | Báo lỗi kích thước phải lớn hơn `0` | Hiển thị: `"Chiều dài và chiều rộng phải lớn hơn 0!"` | **Đạt** |
| **TC06** | Nhập 2 số nguyên dương rồi bấm **"Giải bài toán"** | `a = 5`, `b = 3` | Chu vi $= 2 \times (5 + 3) = 16$; Diện tích $= 5 \times 3 = 15$ | Hiển thị: `"Chu vi = 16 \| Diện tích = 15"` | **Đạt** |
| **TC07** | Bấm **"Nhập lại"**, nhập số thập phân rồi bấm **"Giải bài toán"** | `a = 4.5`, `b = 2.5` | Xóa sạch ô nhập cũ; tính đúng Chu vi $= 14$, Diện tích $= 11.25$ | Nút *Nhập lại* xóa sạch; hiển thị `"Chu vi = 14 \| Diện tích = 11.25"` | **Đạt** |

### 5.2. Đánh giá kết quả thực nghiệm
1. **Về chức năng và độ ổn định:**
   - Ứng dụng chạy mượt mà trên cả máy ảo LDPlayer và điện thoại Android thật, hoạt động **100% offline** sau khi cài đặt file `.apk`.
   - Tính toán chính xác Chu vi và Diện tích cho cả số nguyên và số thập phân; bắt lỗi chặt chẽ trường hợp bỏ trống, nhập chữ hoặc nhập số `<= 0` nhờ khối `is number?` và phép so sánh `<= 0`.
   - Điều hướng giữa 3 màn hình bằng `open another screen` và `close screen` phản hồi nhanh, không gây tràn bộ nhớ.
2. **Về giao diện (UI/UX):**
   - Giao diện tối giản, chữ tiếng Việt rõ ràng, phân tách khung trắng trên nền xám nhạt giúp người dùng dễ đọc đề bài, dễ nhập liệu và thấy ngay kết quả.
3. **Hướng cải tiến trong tương lai:**
   - Bổ sung biểu tượng ứng dụng riêng (*App Icon*) cho `Screen1`.
   - Dùng khối `format as decimal number` để làm tròn đẹp hơn nếu người dùng nhập số thập phân nhiều chữ số lẻ, đồng thời có thể mở rộng thêm các hình học khác (hình vuông, hình tròn, tam giác).

---

## 📂 CẤU TRÚC THƯ MỤC KHO MÃ NGUỒN (REPOSITORY)

```text
MobileBT1/
├── README.md                     # Báo cáo chi tiết bài tập về nhà
├── Image/                        # Thư mục lưu ảnh chụp màn hình Designer, Blocks, Build APK/QR & Điện thoại thật
└── file app/
    └── ChuViDienTichHCN.aia      # Tệp mã nguồn gốc MIT App Inventor (Import trực tiếp để mở lại dự án)
```

### Hướng dẫn mở lại tệp nguồn `.aia` trên MIT App Inventor
1. Tải tệp `file app/ChuViDienTichHCN.aia` về máy tính.
2. Truy cập [https://ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu) → chọn **`Projects`** → **`Import project (.aia) from my computer...`**.
3. Chọn tệp `ChuViDienTichHCN.aia` để xem toàn bộ giao diện `Designer`, khối lệnh `Blocks` hoặc chọn **`Build` → `Android App (.apk)`** để xuất lại file `.apk` và mã `QR` mới.
