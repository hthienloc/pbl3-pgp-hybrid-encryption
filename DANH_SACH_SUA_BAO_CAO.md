# Danh Sách Các Điểm Cần Sửa Trong `Bao_cao_PBL3_Nhom7.docx`

> **Nguồn đối chiếu:** `/home/loccun/Downloads/Bao_cao_PBL3_Nhom7.docx` (34 trang theo phân trang Word) so với mã nguồn thực tế trong `Report/`.

---

## Tổng Hợp Nhanh Theo Trang

| Trang | Mục / Vị trí | Mức độ | Tóm tắt vấn đề |
| :--- | :--- | :--- | :--- |
| **6, 9, 11, 13, 26, 27** | Nhiều mục | Văn phong | Lặp nguyên văn cấu hình RSA-512 + AES-128-GCM ở 7 chỗ |
| **9** | Bảng 3 | Văn phong | Cụm *"mô phỏng tương tác mới"* nhắc so sánh bản cũ |
| **11** | Mục 2.2 | Chính tả / Từ ngữ | Dư dấu phẩy trước *"và"*; dùng từ *"kiểm thực"* |
| **13** | Bảng 6 | Kỹ thuật | Ghi cứng `n` và `C_key` là `512 bit (64 byte)` (thực tế 511–512 bit) |
| **17** | Bảng 7 | Sai lệch code | Ghi *"Base64 / Thập lục phân"* và thiếu trường `"action"` của Socket JSON |
| **18** | Mục 3.5 | Sai lệch code | Chỉ ghi băm `(e, n)`, thực tế băm chuỗi `"RSA:{e}:{n}"` |
| **22** | Mục 4.3 | Sai Hình & Kỹ thuật | Nhầm **Hình 9 và Hình 10** (đúng là **8 và 9**); dễ hiểu nhầm 265 vs 269 byte; cụm *"hai đầu cuối"* |
| **22, 24** | Mục 4.4 | Văn phong | Lặp *"giao diện mới"*, *"thay thế bố cục thẻ tĩnh trước đây"*, *"kiểm thực"* |
| **24** | Mục 4.4 | Sai Hình | Nhầm **Hình 14** (đúng là **Hình 13**) |
| **26** | Mục 4.4 | Văn phong | Cụm *"mọi trạng thái bảo mật"* (nên thu hẹp phạm vi) |
| **27** | Mục 5 (Kết luận) | Văn phong | Cụm *"phiên bản nâng cấp"* |
| **29** | Phụ lục A | Thiếu sót | Thiếu liệt kê tệp `src/rsa.py` trong mô tả thư mục |

---

## Chi Tiết Cần Sửa Theo Từng Trang

### Trang 9 — Bảng 3 (Mục 1.2 / 1.3)
- [ ] **Bỏ chữ *"mới"* thừa trong mô tả công cụ:**
  - *Hiện tại:* `"...mô phỏng tương tác mới..."`
  - *Sửa thành:* Mô tả trực tiếp là ứng dụng web mô phỏng tương tác trên nền NiceGUI, không so sánh với phiên bản cũ.

---

### Trang 11 — Mục 2.2 (So sánh và lựa chọn cấu hình)
- [ ] **Lỗi dấu câu:**
  - *Hiện tại:* `"Trong đề tài này, cấu hình RSA-512 được lựa chọn thống nhất cho mục đích nghiên cứu, và mô phỏng trực quan."`
  - *Sửa thành:* Bỏ dấu phẩy trước *"và"* → `"...cho mục đích nghiên cứu và mô phỏng trực quan."`
- [ ] **Thống nhất thuật ngữ (trang 11, 22, 24, 26):**
  - *Hiện tại:* Dùng từ *"kiểm thực"* ở nhiều đoạn.
  - *Sửa thành:* Đổi đồng bộ sang *"xác thực"* hoặc *"kiểm tra"*.

---

### Trang 13 — Bảng 6 (Kích thước bit các đại lượng mật mã)
- [ ] **Độ dài bit của $n = p \cdot q$ và $C_{\text{key}}$:**
  - *Hiện tại:* Ghi cứng `512 bit (64 byte)`.
  - *Sửa thành:* Ghi `"Danh định 512 bit (511–512 bit, tối đa 64 byte)"` vì tích của hai số nguyên tố 256-bit (bit cao nhất bằng 1) có thể có 511 hoặc 512 bit.
- [ ] **Kiểm tra hiển thị chỉ số trên/dưới (trang 10, 13, 15, 16, 19):**
  - Kiểm tra lại trên Word xem các công thức `GF(2¹²⁸)`, `(1/4)²⁰ ≈ 9,09 × 10⁻¹³`, `2¹⁶ + 1`, `10000000000000001₂`, `GF(2⁸)`, `0¹²⁸`, `125¹⁷` có đang bị mất định dạng superscript/subscript hay không.

---

### Trang 17 — Bảng 7 (Mục 3.5: Cấu trúc gói tin truyền qua mạng)
- [ ] **Định dạng mã hóa của từng trường trong JSON:**
  - *Hiện tại:* Ghi `Vector khởi tạo`, `Bản mã dữ liệu`, `Thẻ xác thực` là `"Chuỗi Base64 / Thập lục phân"`, gói tin gồm 4 thành phần.
  - *Thực tế code (`PGP_RSA_AES_Socket_3_files/pgp_crypto.py` & `client_alice.py`):*
    - Trên **Socket TCP**, chỉ `enc_session_key` truyền dạng **Thập lục phân (`0x...`)**; 3 trường còn lại (`nonce`, `ciphertext`, `auth_tag`) truyền dạng **Base64**; ngoài ra gói JSON gửi đi còn có trường thứ 5 là `"action": "SEND_MESSAGE"`.
    - Trên **Web UI (`gui_nicegui.py`)**, Inspector của `node_net` hiển thị dạng Thập lục phân với tên khóa rút gọn (`C_key`, `IV`, `C_data`, `Tag`).
  - *Cách sửa:* Tách rõ hoặc ghi chú ở Bảng 7: `"Base64 khi truyền qua Socket TCP (kèm trường điều khiển action); Thập lục phân trên Web UI trực quan"`.

---

### Trang 18 — Mục 3.5 (Xác thực dấu vân tay Public Key)
- [ ] **Định dạng dữ liệu đầu vào hàm băm SHA-256:**
  - *Hiện tại:* Chỉ ghi *"băm cặp khóa công khai `(e, n)` bằng hàm băm SHA-256"*.
  - *Thực tế code (`pgp_crypto.py`, hàm `fingerprint`):* Băm chuỗi ASCII có tiền tố và dấu phân cách `f"RSA:{e}:{n}"`.
  - *Cách sửa:* Bổ sung rõ chuỗi đầu vào của SHA-256 là `"RSA:{e}:{n}"` (mã hóa ASCII).

---

### Trang 22 — Mục 4.3 (Thử nghiệm truyền thông Socket TCP)
- [ ] **Sai số thứ tự Hình:**
  - *Hiện tại:* `"Quan sát đối chiếu giữa Hình 9 và Hình 10..."`
  - *Sửa thành:* `"Quan sát đối chiếu giữa Hình 8 và Hình 9..."` (vì **Hình 8** là kết quả chạy Alice, **Hình 9** là kết quả chạy Bob, còn **Hình 10** là giao diện Web SVG).
- [ ] **Dễ gây hiểu nhầm về kích thước gói tin khi sửa 1 bit:**
  - *Hiện tại:* Đưa số liệu gói hợp lệ `265 byte` và gói sửa 1 byte `269 byte` cạnh nhau mà không giải thích nguyên nhân.
  - *Thực tế code (`client_alice.py`, hàm `tamper_ciphertext`):* Chỉ đảo bit `raw[0] ^= 0xFF` nên độ dài bản mã và chuỗi Base64 **không đổi**.
  - *Cách sửa:* Ghi chú rõ chênh lệch `265 byte` và `269 byte` là do độ dài thông điệp nhập ở hai lần chạy khác nhau, không phải do thao tác đảo bit làm tăng 4 byte.
- [ ] **Từ ngữ dịch thô:**
  - *Hiện tại:* `"hai đầu cuối"`
  - *Sửa thành:* `"hai máy (Alice và Bob)"`.

---

### Trang 22 & 24 — Mục 4.4 (Mô phỏng trực quan Web UI)
- [ ] **Bỏ các câu so sánh với phiên bản cũ:**
  - *Trang 22:* Xóa các cụm *"thiết kế lại hoàn chỉnh"*, *"giao diện mới thay thế bố cục thẻ tĩnh trước đây"*.
  - *Trang 24:* Xóa cụm *"giao diện mới tổ chức năm bước xử lý..."*.
  - *Cách sửa:* Mô tả trực tiếp giao diện hiện tại gồm 2 trang: Sơ đồ tương tác SVG và Chi tiết thuật toán 5 khối.
- [ ] **Sai số thứ tự Hình (Trang 24):**
  - *Hiện tại:* `"...cùng khay tóm tắt dữ liệu thật như ở Hình 14."`
  - *Sửa thành:* `"...như ở Hình 13."` (**Hình 13** là Khối 2 AES-128-GCM có dải tóm tắt dữ liệu thật; **Hình 14** là Khối 3 RSA-512).

---

### Trang 26 — Cuối Mục 4.4 / Tổng kết thử nghiệm
- [ ] **Giảm mức độ khẳng định quá rộng:**
  - *Hiện tại:* `"...tái lập chính xác mọi trạng thái bảo mật..."`
  - *Sửa thành:* `"...tái lập chính xác các kịch bản kiểm thử an toàn đã thiết kế..."`

---

### Trang 27 — Mục 5 (Kết luận)
- [ ] **Bỏ cụm *"phiên bản nâng cấp"*:**
  - *Cách sửa:* Nêu trực tiếp hệ thống Web mô phỏng tương tác và truyền thông Socket TCP mà không dùng từ *"nâng cấp"*.
- [ ] **Rà soát lặp ý toàn bài (Trang 6, 9, 11, 13, 26, 27):**
  - Ý *"thống nhất cấu hình RSA-512 (hai số nguyên tố 256-bit) bảo vệ khóa phiên AES-128"* đang lặp lại 7 lần; chỉ cần giữ đầy đủ ở **Mục 2.2 / Bảng 6**, các chỗ khác rút gọn thành *"cấu hình RSA-512 + AES-128-GCM"*.

---

### Trang 29 — Phụ lục A (Cấu trúc thư mục mã nguồn)
- [ ] **Thiếu mô tả tệp `src/rsa.py`:**
  - Thư mục `Report/src/` hiện có tệp `rsa.py` (bản cài đặt RSA cơ bản độc lập ban đầu) nhưng chưa được liệt kê trong Phụ lục A.
  - *Cách sửa:* Bổ sung 1 dòng mô tả cho `src/rsa.py` hoặc xóa tệp nếu không còn dùng.

---

### Ghi chú thêm về mã nguồn (không bắt buộc sửa báo cáo, để đồng bộ nếu cần)
- `client_alice.py` (`MAX_PACKET = 4 * 1024 * 1024` khi nhận, `1_000_000` khi gửi) đang lệch với `server_bob.py` (`MAX_PACKET = 1_000_000`).
- Chuỗi `"100%"` vẫn còn trong vài dòng log/print của `src/hybrid_demo.py`, `client_alice.py` và `src/gui_nicegui.py` (trong văn bản DOCX đã bỏ).
