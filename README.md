# Hybrid Encryption Simulator (RSA-512 + AES-128-GCM)

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![NiceGUI](https://img.shields.io/badge/UI-NiceGUI-5898D4)
![PyCryptodome](https://img.shields.io/badge/AES--GCM-PyCryptodome-0F766E)
![Purpose](https://img.shields.io/badge/Scope-Academic%20Simulation-64748B)

Mã nguồn mô phỏng cơ chế **mã hóa lai (Hybrid Encryption)** dựa trên nguyên lý của **OpenPGP** (RFC 9580), kết hợp thuật toán **RSA-512** (tự cài đặt bằng Python) để bảo vệ khóa phiên và **AES-128-GCM** (PyCryptodome) để mã hóa dữ liệu kèm kiểm tra tính toàn vẹn.

Dự án bao gồm thư viện mật mã dùng chung, chương trình kiểm thử dòng lệnh (CLI), truyền thông Client–Server qua **TCP Socket**, và ứng dụng web mô phỏng tương tác trên nền **NiceGUI**.

> **Lưu ý bảo mật:** Đây là mô hình phục vụ học tập và mô phỏng nguyên lý. Hệ thống sử dụng cấu hình danh định RSA-512, chưa áp dụng cơ chế đệm an toàn (như RSA-OAEP), chưa hỗ trợ chữ ký số, AAD hay định dạng gói tin chuẩn OpenPGP; không sử dụng để bảo vệ dữ liệu thực tế.

---

## Thông tin học phần

| Mục | Nội dung |
|---|---|
| Học phần | PBL3: Mạng máy tính |
| Đơn vị | Khoa Điện tử và Trí tuệ Nhân tạo — Trường Đại học Bách Khoa, Đại học Đà Nẵng |
| Giảng viên hướng dẫn | TS. Trần Thị Minh Hạnh |
| Thành viên Nhóm 7 | Vũ Duy Dương (`106230007`), Huỳnh Thiện Lộc (`106230052`), Phan Vĩnh Sơn (`106230059`) |

---

## Giao diện mô phỏng web (NiceGUI)

Ứng dụng web tại `http://localhost:8080` gồm hai màn hình: **Sơ đồ tương tác (`/`)** và **Chi tiết thuật toán (`/algorithms`)**.

### 1. Sơ đồ tương tác — Truyền thông hợp lệ
![Giao diện mô phỏng truyền thông hợp lệ](docs/images/simulator-valid.png)

### 2. Sơ đồ tương tác — Sửa đổi 1 byte bản mã
Sửa byte đầu của `C_data` (`C_data[0] ^= 0xFF`) trên kênh mô phỏng; phía Bob phát hiện sai lệch thẻ xác thực (`MAC check failed`) và từ chối gói tin.
![Giao diện mô phỏng sửa đổi 1 byte bản mã](docs/images/simulator-tampered.png)

### 3. Sơ đồ tương tác — Sử dụng sai khóa bí mật RSA
Dùng khóa bí mật giả (`Eve`) khi giải mã `C_key`; hệ thống báo lỗi không khôi phục được khóa phiên hợp lệ.
![Giao diện mô phỏng sử dụng sai khóa bí mật RSA](docs/images/simulator-wrong-key.png)

### 4. Chi tiết thuật toán — Khối AES-128-GCM
Minh họa cấu trúc 10 vòng AES-128 (vòng 0 chỉ `AddRoundKey`, vòng 1–9 đủ 4 phép biến đổi, vòng 10 bỏ `MixColumns`), chế độ CTR, tích lũy GHASH và tạo `Tag = S ⊕ AES_K(J_0)`.
![Giao diện chi tiết thuật toán AES-128-GCM](docs/images/algorithms-aes-gcm.png)

### 5. Chi tiết thuật toán — Khối mã hóa RSA
Hiển thị quy trình chuyển khóa phiên `K` từ Hex sang số nguyên, kiểm tra `K < n`, và tính lũy thừa mô-đun `C_key = K^e mod n`.
![Giao diện chi tiết thuật toán RSA](docs/images/algorithms-rsa.png)

---

## Thông số mật mã và giao thức

| Thành phần | Cấu hình | Ghi chú |
|---|---|---|
| Số nguyên tố RSA `p`, `q` | 256 bit mỗi số | Kiểm tra Miller–Rabin với `k = 20` vòng |
| Modulus RSA `n = p · q` | 511–512 bit (tối đa 64 byte) | Cấu hình RSA-512 danh nghĩa, mặc định `e = 65537` |
| Khóa phiên AES `K` | 128 bit (16 byte) | Sinh ngẫu nhiên bằng `os.urandom(16)`, thỏa `0 ≤ K < 2^128 < n` |
| Khóa phiên mã hóa `C_key` | Tối đa 512 bit (64 byte) | Truyền qua Socket TCP dạng Hex (`0x...`) |
| Nonce | 96 bit (12 byte) | Sinh mới cho mỗi thông điệp; truyền dạng Base64 |
| Thẻ xác thực `Tag` | 128 bit (16 byte) | `Tag = S ⊕ AES_K(J_0)` (`AAD` rỗng); truyền dạng Base64 |
| Đóng khung TCP | 4 byte Big-Endian + JSON | Giới hạn gói gửi/nhận server `1.000.000` byte (1 MB), cổng `5000` |
| Dấu vân tay khóa công khai | SHA-256 (64 ký tự hex) | Băm chuỗi ASCII `"RSA:{e}:{n}"` để đối chiếu thủ công |

---

## Cấu trúc thư mục

```text
.
├── algorithms/                     # Thư viện mật mã dùng chung
│   ├── __init__.py
│   ├── euclid.py                   # Thuật toán Euclid mở rộng & nghịch đảo mô-đun
│   ├── rsa.py                      # Miller–Rabin, sinh khóa RSA, mã hóa/giải mã
│   ├── aes_gcm.py                  # AES-128-GCM (PyCryptodome, namespace Cryptodome)
│   └── hybrid_pgp.py               # Đóng gói (Alice) & giải mã/xác thực (Bob)
├── PGP_RSA_AES_Socket_3_files/     # Demo truyền thông TCP Socket 2 máy
│   ├── pgp_crypto.py               # Chuyển đổi JSON Hex/Base64 & SHA-256 fingerprint
│   ├── server_bob.py               # TCP Server lắng nghe tại cổng 5000
│   └── client_alice.py             # TCP Client hỗ trợ 3 chế độ kiểm thử
├── src/                            # Chương trình kiểm thử và giao diện web
│   ├── hybrid_demo.py              # Demo CLI 3 kịch bản trên một máy
│   ├── gui_nicegui.py              # Web Simulator NiceGUI tại cổng 8080
│   └── rsa.py                      # Bản RSA số học độc lập (minh họa p=61, q=53)
├── docs/images/                    # Ảnh chụp giao diện minh họa cho README
├── requirements.txt                # Các gói phụ thuộc Python
├── .gitignore
└── README.md
```

---

## Cài đặt

```bash
python3 -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Thư viện gồm `pycryptodomex>=3.20.0` và `nicegui>=2.0.0`. Riêng `src/rsa.py` chỉ dùng thư viện chuẩn của Python.

---

## Hướng dẫn chạy

### 1. Giao diện mô phỏng web (NiceGUI)
```bash
python3 src/gui_nicegui.py
```
Mở trình duyệt tại `http://localhost:8080` (trang `/` cho sơ đồ tương tác, `/algorithms` cho chi tiết 5 khối thuật toán).

### 2. Kiểm thử dòng lệnh (CLI)
```bash
python3 src/hybrid_demo.py
```

### 3. Ví dụ RSA số học độc lập
```bash
python3 src/rsa.py
```

### 4. Truyền thông TCP Socket giữa 2 máy (LAN hoặc localhost)
Trên máy nhận (**Bob**), chạy server trước và ghi nhận IP LAN + dấu vân tay SHA-256:
```bash
python3 PGP_RSA_AES_Socket_3_files/server_bob.py
```
Trên máy gửi (**Alice**), truyền địa chỉ IP của Bob (nếu bỏ trống sẽ hỏi nhập, mặc định `127.0.0.1`):
```bash
python3 PGP_RSA_AES_Socket_3_files/client_alice.py <IP_CUA_BOB>
```

---

## Kịch bản kiểm thử

| Kịch bản | Mô tả | CLI (`hybrid_demo.py`) | TCP (`client_alice.py`) | Kết quả mong đợi |
|---|---|---|---|---|
| 1. Dữ liệu hợp lệ | Bob dùng đúng khóa bí mật RSA để khôi phục `K'` và giải mã AES-GCM | Chạy tự động | Chế độ `[1]` | Khôi phục chính xác thông điệp gốc |
| 2. Sửa đổi bản mã | Đảo byte đầu tiên của `ciphertext` (`raw[0] ^= 0xFF`) | Chạy tự động | Chế độ `[2]` | `MAC check failed`, từ chối gói tin |
| 3. Sai khóa / sai `C_key` | Dùng khóa bí mật của Eve (CLI) hoặc sửa bit cuối `enc_session_key` (TCP) | Dùng khóa Eve | Chế độ `[3]` (`^ 0x1`) | Từ chối giải mã (vượt 128 bit hoặc lỗi Tag) |

---

## Ghi chú lưu trữ

Bản nháp báo cáo Typst và ghi chú cũ đã được gỡ khỏi nhánh `main` để repo gọn hơn; toàn bộ vẫn được lưu trong git tag `archive/typst-report`.

---

## Giấy phép

Dự án phục vụ mục đích học tập và nghiên cứu trong học phần PBL3: Mạng máy tính.
