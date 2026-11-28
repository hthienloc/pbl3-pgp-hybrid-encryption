# CẨM NANG ÔN TẬP BẢO VỆ — BÁM SÁT BÁO CÁO NHÓM 7 (`Bao_cao_PBL3_Nhom7.docx`)

**Đề tài:** Nghiên cứu và mô phỏng cơ chế mã hóa lai (Hybrid Encryption) kết hợp RSA và AES-GCM theo chuẩn OpenPGP  
**GVHD:** TS. Trần Thị Minh Hạnh | **Nhóm 7:** Vũ Duy Dương (34%), Huỳnh Thiện Lộc (33%), Phan Vĩnh Sơn (33%)

---

## CHƯƠNG 1. GIỚI THIỆU (Trang 1–4)

### 1.1. Bối cảnh và phân biệt PGP với OpenPGP (Bảng 2, Hình 1)
- **4 tính chất an toàn mạng (theo Stallings [1]):** Bí mật (*Confidentiality*), Toàn vẹn (*Integrity*), Xác thực (*Authentication*), Chống chối bỏ (*Non-repudiation*).
- **Phân biệt PGP vs OpenPGP (Bảng 2):**
  - **PGP:** Phần mềm ứng dụng cụ thể do Phil Zimmermann viết năm 1991, sau thành sản phẩm thương mại độc quyền.
  - **OpenPGP (RFC 4880 [4], RFC 9580 [5]):** Bộ **tiêu chuẩn kỹ thuật mở** do IETF chuẩn hóa để các phần mềm khác nhau (như GnuPG) giao tiếp tương thích.
  - **Phạm vi đề tài:** Mô phỏng nguyên lý kiến trúc mã hóa lai của chuẩn OpenPGP ở tầng bảo mật dữ liệu và khóa phiên (Hình 1).

### 1.2. Mục tiêu và phạm vi đề tài (5 mục tiêu, 3 yêu cầu kỹ thuật)
- **3 yêu cầu kỹ thuật trọng tâm:** (1) Giữ bí mật thông điệp, (2) Phát hiện sai lệch dữ liệu trên đường truyền, (3) Xác thực thủ công khóa công khai qua dấu vân tay SHA-256.
- **Cấu hình thống nhất toàn đồ án:** **RSA-512** ($p, q$ mỗi số 256 bit) + **AES-128-GCM** (khóa phiên 128 bit).
- **Ngoài phạm vi mô phỏng:** RSA-OAEP (PKCS #1 / RFC 8017 [7]), chữ ký số, mạng lưới tin cậy (Web of Trust), định dạng gói nhị phân đa tầng của OpenPGP đầy đủ.

> **Câu hỏi dừng lại suy ngẫm 1 (Chương 1):** Nếu cô hỏi *"Đề tài của nhóm em là làm phần mềm PGP hay chuẩn OpenPGP? Vì sao chưa làm chữ ký số và RSA-OAEP?"*, bạn trả lời thế nào?
> <details>
> <summary>Gợi ý trả lời</summary>
> <ul>
>   <li>Nhóm mô phỏng <b>nguyên lý mã hóa lai theo chuẩn mở OpenPGP (RFC 4880 / RFC 9580)</b> chứ không làm lại phần mềm thương mại PGP.</li>
>   <li>Đồ án tập trung giải quyết 3 bài toán cốt lõi (bí mật dữ liệu bằng AES-128-GCM, trao đổi khóa bằng RSA-512 tự cài đặt, và phát hiện giả mạo qua GHASH + dấu vân tay SHA-256). Các phần mở rộng như RSA-OAEP hay chữ ký số để xác thực người gửi được nhóm xác định rõ là <b>hướng phát triển</b> ở Chương 5.</li>
> </ul>
> </details>

---

## CHƯƠNG 2. CÁC NGHIÊN CỨU VÀ PHƯƠNG PHÁP LIÊN QUAN (Trang 5–6)

### 2.1. Tổng quan AES-GCM và RSA
- **AES (FIPS 197 [2], 2001):** Thay thế DES; mã hóa khối 128 bit theo cấu trúc mạng thay thế – hoán vị (**SPN**), hỗ trợ khóa 128/192/256 bit.
- **Tại sao không dùng ECB hay CBC thuần?** Vì ECB/CBC chỉ bảo vệ *tính bí mật*, không tự phát hiện được việc kẻ tấn công sửa bit bản mã.
- **AES-GCM (McGrew & Viega 2004 [9], NIST SP 800-38D [10]):** Thuộc nhóm **AEAD**, kết hợp **CTR** (mã hóa dòng song song) + **GHASH** trên trường $GF(2^{128})$ sinh thẻ **MAC 128 bit**.
- **RSA (Rivest–Shamir–Adleman 1977 [3], từ ý tưởng Diffie–Hellman 1976 [11], chuẩn PKCS #1 / RFC 8017 [7]):** Dựa trên độ khó bài toán phân tích thừa số nguyên tố $n = p \cdot q$.

### 2.2. Kiến trúc mã hóa lai trong OpenPGP (Bảng 4, Phương trình (1))
- **Bảng 4 (So sánh AES-128-GCM vs RSA-512):**
  - *Cơ chế khóa:* 1 khóa bí mật chung 128 bit $\leftrightarrow$ cặp khóa $(e,n)$ và $(d,n)$.
  - *Tốc độ:* Rất nhanh (tra bảng, dịch byte, XOR) $\leftrightarrow$ chậm (lũy thừa mô-đun số lớn).
  - *Dung lượng:* Mã hóa thông điệp dài nhờ CTR $\leftrightarrow$ chỉ mã hóa số nguyên $< n$.
  - *Phân phối khóa:* Khó gửi trực tiếp qua mạng mở $\leftrightarrow$ công bố khóa công khai thuận tiện.
  - *Toàn vẹn:* Tích hợp sẵn thẻ GHASH 128 bit $\leftrightarrow$ tự thân RSA không phát hiện sửa bit.
- **Phương trình (1):** $\text{PGP\_Packet} = \{\text{RSA}_{e_B}(K),\, \text{AES}_K(M)\}$.

> **Câu hỏi dừng lại suy ngẫm 2 (Chương 2):** Tại sao báo cáo nói hệ thống thực tế cần nâng RSA lên tối thiểu 2048 bit kèm **RSA-OAEP** để đạt chuẩn **IND-CCA2**?
> <details>
> <summary>Gợi ý trả lời</summary>
> <ul>
>   <li>RSA-512 có thể bị phân tích thừa số bằng phần cứng hiện đại, nên chỉ dùng để minh họa nghiên cứu.</li>
>   <li>RSA nguyên bản (Textbook RSA) mang tính tất định (deterministic) và có thể bị tấn công chọn bản mã thích ứng hoặc tấn công số mũ nhỏ Coppersmith [8]; đệm ngẫu nhiên <b>RSA-OAEP</b> giúp bản mã ngẫu nhiên hóa và đạt an toàn <b>IND-CCA2</b>.</li>
> </ul>
> </details>

---

## CHƯƠNG 3. PHƯƠNG PHÁP THỰC HIỆN (Trang 7–14)

### 3.1. Quy trình 5 giai đoạn giữa Alice và Bob (Bảng 5, Hình 2)
Nhớ nhanh **Bảng 5** theo 5 giai đoạn:
- **GĐ 0 — Khởi tạo khóa:** Bob sinh cặp khóa RSA-512 $(e,n)$ và $(d,n)$; Alice nhận $(e,n)$ và đối chiếu dấu vân tay SHA-256 qua kênh ngoài.
- **GĐ 1 — Sinh khóa phiên:** Alice dùng **CSPRNG** (`os.urandom(16)`) sinh khóa phiên $K$ 128 bit (16 byte) dùng 1 lần; Bob mở cổng TCP 5000 chờ kết nối.
- **GĐ 2 — Mã hóa hai lớp:** Alice dùng AES-128-GCM mã hóa $M$ với $K$ $\rightarrow$ $(C_{\text{data}}, \text{IV}, \text{Tag})$; dùng RSA-512 mã hóa $K$ với $(e,n)$ $\rightarrow$ $C_{\text{key}}$.
- **GĐ 3 — Đóng gói & truyền:** Alice đóng gói JSON, gắn tiền tố 4 byte độ dài (Big-Endian) gửi qua TCP; Bob đọc 4 byte độ dài trước rồi đọc đủ phần thân JSON.
- **GĐ 4 — Xác thực & giải mã:** Bob dùng $d$ giải mã RSA lấy $K'$; tính lại GHASH đối chiếu Tag $\rightarrow$ khớp mới giải mã ra $M'$, rồi báo trạng thái về Alice.

### 3.2. Cơ sở toán học RSA & Quy ước kích thước (Phương trình (2)–(6), Bảng 6)
1. **Kiểm tra nguyên tố Miller–Rabin [12] ($k = 20$ vòng):**
   - Xác suất hợp số lọt qua $\le (1/4)^{20} \approx 9{,}09 \times 10^{-13}$.
2. **Phương trình (2) & (3):** $n = p \cdot q$ và $\phi(n) = (p-1)(q-1)$.
3. **Số mũ công khai Fermat $e = 65537 = 2^{16} + 1$:**
   - Nhị phân $10000000000000001_2$ chỉ có **2 bit `1`** $\rightarrow$ Square-and-Multiply chỉ cần **16 phép bình phương + 1 phép nhân**.
4. **Phương trình (4) — Euclid mở rộng:** $e \cdot d \equiv 1 \pmod{\phi(n)}$ trong thời gian $O(\log \phi(n))$.
5. **Phương trình (5) & (6):** $C_{\text{key}} = K^e \bmod n$ và $K' = (C_{\text{key}})^d \bmod n$. Chứng minh $K'=K$ bằng **Định lý Euler** (và trường hợp hiếm $\gcd(K,n) \ne 1$ dùng Định lý Fermat nhỏ + CRT).
6. **Bảng 6 (6 đại lượng mật mã):**
   - $p, q$: 256 bit (32 byte) | $n$: 512 bit (lưu ý thực tế 511–512 bit) | $K$: 128 bit (16 byte, luôn thỏa $K < 2^{128} < n$) | $C_{\text{key}}$: tối đa 64 byte | $\text{IV}$: 96 bit (12 byte) | $\text{Tag}$: 128 bit (16 byte).

> **Câu hỏi dừng lại suy ngẫm 3 (Mục 3.2):** Khi chứng minh $K' = (C_{\text{key}})^d \bmod n = K$ bằng Định lý Euler, điều kiện $\gcd(K, n) = 1$ có phải lúc nào cũng đúng không? Nếu chẳng may $K$ chia hết cho $p$ thì sao?
> <details>
> <summary>Gợi ý trả lời</summary>
> Không nhất thiết lúc nào cũng nguyên tố cùng nhau (dù xác suất $K$ là bội của $p$ hoặc $q$ cực nhỏ $\approx 2^{-255}$). Nếu xảy ra $\gcd(K, n) \ne 1$ (chẳng hạn $K$ chia hết cho $p$), vẫn chứng minh được $K^{e \cdot d} \equiv K \pmod p$ và $\pmod q$ nhờ Định lý Fermat nhỏ, sau đó gộp theo <b>Định lý Số dư Trung Hoa (CRT)</b> để suy ra $K^{e \cdot d} \equiv K \pmod n$.
> </details>

### 3.3. Lý thuyết AES-128 SPN (Hình 3)
- Khối 16 byte xếp thành ma trận $4 \times 4$ byte; **Key Expansion** sinh **11 khóa vòng** $K_0, \dots, K_{10}$.
- Đi qua: Cộng khóa khởi tạo (vòng 0) $\rightarrow$ 9 vòng đầy đủ $\rightarrow$ vòng 10 (**bỏ `MixColumns`**).
- 4 phép toán mỗi vòng (tạo *confusion* & *diffusion*):
  - `SubBytes`: Thế byte qua S-box trên $GF(2^8)$ + biến đổi afin (bước phi tuyến duy nhất).
  - `ShiftRows`: Hàng $0,1,2,3$ dịch trái $0,1,2,3$ byte.
  - `MixColumns`: Nhân cột với đa thức cố định trên $GF(2^8)$ (bỏ ở vòng 10).
  - `AddRoundKey`: XOR trạng thái với khóa vòng $K_r$.

### 3.4. Chế độ AES-GCM (AEAD) (Hình 4, Phương trình (7)–(11))
- **Phương trình (7) & (8) — Bộ đếm:**
  - $J_0 = \text{Nonce} \,\|\, 00000001_{16}$ (dành cho Tag cuối).
  - $\text{CB}_i = \text{inc}_{32}(\text{CB}_{i-1}) = \text{Nonce} \,\|\, (i+1)_{32}$ ($i \ge 1$, dành cho dữ liệu).
- **Phương trình (9) — Mã hóa dòng CTR:** $C_i = P_i \oplus \text{AES}_K(\text{CB}_i)$ $\rightarrow$ **không cần padding**, tính song song được.
- **Phương trình (10) & (11) — Xác thực GHASH trên $GF(2^{128})$:**
  - Khóa băm $H = \text{AES}_K(0^{128})$; đa thức bất khả quy $f(x) = x^{128} + x^7 + x^2 + x + 1$ (PT 10).
  - Nhân dồn Horner $X_i = (X_{i-1} \oplus C_i) \cdot H$ từ $X_0 = 0^{128}$.
  - Thẻ xác thực (PT 11): $\text{Tag} = \big((X_m \oplus (\text{len}_{64}(A) \,\|\, \text{len}_{64}(C))) \cdot H\big) \oplus \text{AES}_K(J_0)$ (trong đồ án dữ liệu bổ sung $A$ rỗng).
- **Nguyên tắc bắt buộc:** Không bao giờ tái sử dụng cùng một cặp $(K, \text{Nonce})$.

> **Câu hỏi dừng lại suy ngẫm 4 (Mục 3.3–3.4):** Trong AES-128, tại sao vòng 10 bỏ `MixColumns`? Còn trong AES-GCM, tại sao chế độ CTR không cần padding như CBC?
> <details>
> <summary>Gợi ý trả lời</summary>
> <ul>
>   <li><b>Vòng 10 bỏ MixColumns:</b> Để giữ cấu trúc đối xứng giữa mạch mã hóa và mạch giải mã (giúp tối ưu thiết kế phần cứng/thuật toán), vì <code>MixColumns</code> chỉ là phép khuếch tán tuyến tính không ảnh hưởng đến bảo mật nếu thiếu ở vòng cuối.</li>
>   <li><b>CTR không cần padding:</b> Vì AES chỉ mã hóa bộ đếm $\text{CB}_i$ (luôn đủ 128 bit) để tạo chuỗi khóa, sau đó cắt đúng số bit bằng khối bản rõ cuối $P_m$ rồi thực hiện phép XOR.</li>
> </ul>
> </details>

### 3.5. Đóng khung Socket TCP & Dấu vân tay (Bảng 7, Hình 5, Phương trình (12))
- **Vấn đề TCP:** Truyền theo luồng byte liên tục $\rightarrow$ có thể phân mảnh (*fragmentation*) hoặc dính gói.
- **Giải pháp:** Gắn **4 byte độ dài (Big-Endian)** trước chuỗi JSON UTF-8; máy nhận đọc đủ 4 byte đầu rồi đọc tiếp đúng số byte thân gói.
- **Bảng 7 (4 thành phần mật mã trong gói tin):** `enc_session_key` (512 bit), `nonce` (12 byte), `ciphertext` (bằng độ dài $M$), `auth_tag` (16 byte).
- **Phương trình (12) — Dấu vân tay SHA-256:** Chống **MITM** đánh tráo khóa công khai khi tải qua mạng; băm khóa công khai của Bob thành chuỗi hex **64 ký tự** để hai bên đối chiếu qua kênh ngoài.

---

## CHƯƠNG 4. THỰC NGHIỆM VÀ KẾT QUẢ (Trang 15–24)

### 4.1. Ví dụ số học nhỏ (Bảng 8, Hình 6)
- $p = 61, q = 53 \Rightarrow n = 3233, \phi(n) = 3120$.
- Chọn $e = 17 \Rightarrow$ Euclid mở rộng tìm $d = 2753$ (vì $17 \times 2753 = 46801 = 15 \times 3120 + 1$).
- Với $M = 125$: Mã hóa $C = 125^{17} \bmod 3233 = 1516$; Giải mã $M' = 1516^{2753} \bmod 3233 = 125$.

### 4.2. Ba kịch bản kiểm thử an toàn (Bảng 9)
1. **Kịch bản 1 (Hợp lệ):** Đúng khóa bí mật, không sửa dữ liệu $\rightarrow$ **Đạt** (khôi phục đúng $M$).
2. **Kịch bản 2 (Sửa bit bản mã):** Đảo bit byte đầu của bản mã (`C_data[0] ^= 0xFF`) $\rightarrow$ **Đạt** (báo lỗi `MAC check failed`, hủy gói tin).
3. **Kịch bản 3 (Dùng sai khóa bí mật):** Dùng khóa khác (Eve) giải mã $\rightarrow$ **Đạt** (khóa phiên thu được sai lệch / vượt quá 128 bit $\rightarrow$ từ chối).

### 4.3. Thực nghiệm Socket TCP mạng LAN (Hình 7, 8, 9)
- **Bob (Server):** Nạp/sinh khóa RSA-512, tự lấy IP LAN (ví dụ `192.168.1.15`), in dấu vân tay SHA-256 (`af52d6c0...`), mở **cổng 5000**.
- **Alice (Client):** Nhập IP Bob, tải khóa công khai nếu chưa có, đối chiếu dấu vân tay khớp với Bob, rồi chạy 3 chế độ gửi tin.
- **Kết quả quan sát (Hình 8 & Hình 9):** Chế độ 1 (gói 265 byte) giải mã thành công; Chế độ 2 (gói 269 byte) báo `MAC check failed`; Chế độ 3 (gói 265 byte) lỗi ngay sau giải mã RSA do khóa phiên vượt 128 bit.

### 4.4. Giao diện web mô phỏng NiceGUI (Hình 10–14)
- **Màn hình 1 — Sơ đồ tương tác (`/`):** 9 khối xử lý + 11 đường liên kết chia làm Alice, Kênh TCP :5000, Bob, Khối RSA-512; đổi màu theo trạng thái (xám/vàng/xanh/đỏ/tím); click vào khối/mũi tên xem công thức và dữ liệu thật ở bảng thanh tra bên phải (Hình 10, 11, 12 cho 3 kịch bản).
- **Màn hình 2 — Chi tiết thuật toán (`/algorithms`):** Đường ống 5 khối nối tiếp dữ liệu thật (1: Sinh khóa RSA-512 $\rightarrow$ 2: AES-128-GCM $\rightarrow$ 3: RSA Enc $\rightarrow$ 4: RSA Dec $\rightarrow$ 5: AES Dec & GHASH), kèm sơ đồ nội bộ SVG theo ngữ cảnh và khung 3 cột *Đầu vào – Xử lý – Đầu ra* (Hình 13, 14).

> **Câu hỏi dừng lại suy ngẫm 5 (Chương 4):** Trong Mục 4.3, tại sao chế độ gửi hợp lệ có gói tin 265 byte mà chế độ sửa 1 byte bản mã lại ghi 269 byte — có phải sửa 1 bit làm tăng 4 byte gói tin không?
> <details>
> <summary>Gợi ý trả lời</summary>
> <b>Không.</b> Thao tác đảo bit 1 byte (<code>raw[0] ^= 0xFF</code>) giữ nguyên độ dài bản mã. Chênh lệch 265 byte và 269 byte trong ảnh chụp thực nghiệm là do <b>độ dài bản rõ nhập vào ở hai lần chạy thử khác nhau</b>. (Nắm chắc điểm này để giải thích ngay nếu cô hỏi!).
> </details>

---

## CHƯƠNG 5. KẾT LUẬN & HƯỚNG PHÁT TRIỂN (Trang 25)

- **3 hướng mở rộng nêu trong báo cáo:**
  1. Tích hợp **chữ ký số** (SHA-256 + khóa bí mật người gửi) để bổ sung xác thực nguồn gốc và chống chối bỏ.
  2. Nâng tham số lên **RSA $\ge$ 2048 bit + RSA-OAEP** (RFC 8017 [7]) và hỗ trợ dữ liệu bổ sung không mã hóa (*Associated Data*) trong AEAD.
  3. Đánh giá định lượng hiệu năng truyền tệp lớn (vài MB đến hàng trăm MB) giữa mã hóa lai và mã hóa thuần bất đối xứng.

---

## BẢNG NHỚ NHANH PHẢN BIỆN THEO ĐÚNG BÁO CÁO & CODE

| Câu hỏi dễ gặp từ giảng viên | Trả lời ngắn gọn (khớp báo cáo + code) |
| :--- | :--- |
| **Phần nào nhóm tự code, phần nào dùng thư viện?** | Tự code **100% số học RSA** (`euclid.py`, `rsa.py`: Miller–Rabin $k=20$, Euclid mở rộng, Square-and-Multiply), **đóng gói lai** (`hybrid_pgp.py`), **Socket framing + SHA-256** (`PGP_RSA_AES_Socket_3_files/`), và **Web UI NiceGUI** (`gui_nicegui.py`). Riêng **AES-128-GCM** dùng `PyCryptodome` (`aes_gcm.py`) để đảm bảo an toàn cài đặt mật mã đối xứng. |
| **Trong Bảng 7 ghi Base64 / Thập lục phân, thực tế Socket truyền gì?** | Trên Socket TCP (`pgp_crypto.py`), `enc_session_key` truyền dạng **Thập lục phân (`0x...`)**, còn 3 trường `nonce`, `ciphertext`, `auth_tag` truyền dạng **Base64** (kèm trường `"action": "SEND_MESSAGE"`). Trên Web UI hiển thị dạng Hex để dễ quan sát. |
| **Trong Mục 3.5 dấu vân tay băm gì?** | Tính SHA-256 của chuỗi ASCII `"RSA:{e}:{n}"` ra 64 ký tự hex (`fingerprint` trong `pgp_crypto.py`). |
| **Nếu kẻ tấn công sửa cả `C_data` và `Tag`?** | Không tính lại được `Tag` hợp lệ vì không có khóa phiên $K$ để tạo $H = \text{AES}_K(0^{128})$ và $\text{AES}_K(J_0)$. |
| **Nếu cô thấy trong bản DOCX ghi nhầm "Hình 9 và Hình 10" (tr.22) hoặc "Hình 14" (tr.24)?** | Chủ động nhận và đính chính ngắn gọn: kết quả Bob/Alice là **Hình 8 và Hình 9**, còn dải tóm tắt AES-GCM là **Hình 13** (lỗi đánh số tham chiếu chéo khi xuất DOCX). |
