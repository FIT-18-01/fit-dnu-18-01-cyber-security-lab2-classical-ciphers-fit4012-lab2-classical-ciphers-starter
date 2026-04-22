# Report 1 Page – FIT4012 Lab 2

## 1. Mục tiêu
Tóm tắt ngắn gọn mục tiêu của bài lab.

## 2. Cách làm
- Hoàn thiện Caesar Cipher cho chữ thường, dấu cách và giải mã.
- Hoàn thiện Rail Fence Cipher cho giải mã, giữ dấu cách, kiểm tra đầu vào và đọc file.
- Chạy thử trên nhiều test case.

## 3. Kết quả chính
### 3.1 Caesar Cipher
| Input | Key | Ciphertext / Plaintext | Nhận xét |
|---|---:|---|---|
| I LOVE YOU | 3 | L ORYH BRX | Xử lý tốt chữ in hoa, giữ được dấu cách. |
| hello world | 5 | mjqqt btwqi | Các chữ cái dịch chuyển chính xác 5 vị trí. |
| LORYH BRX | 3 | ILOVE YOU | Giải mã thành công, tuy chuỗi ban đầu đề cho thiếu 1 khoảng trắng ở đầu. |

### 3.2 Rail Fence Cipher
| Input | Rails | Ciphertext / Plaintext | Nhận xét |
|---|---:|---|---|
| I LOVE YOU | 2 | ILV O OEYU | 10 ký tự chia thành 2 dòng, bao gồm cả khoảng trắng. |
| I LOVE YOU | 4 | I  EYLVOOU | Đường zigzag đi sâu 4 hàng, kết quả khớp logic. |
| IOEOLVYU | 2 | ILOVEYOU | Hàm giải mã hoạt động hoàn hảo. |

### 3.3 Input validation / file input
- Trường hợp đầu vào không hợp lệ:(`HELLO!@#`) Báo lỗi `Invalid input. Only letters and spaces are allowed.` và thoát chương trình.
- Kết quả đọc từ `data/input.txt`:Output ra chính xác `Message from file: I LOVE YOU`.

## 4. Kết luận
Bài lab giúp em hiểu rõ bản chất của thuật toán xê dịch chuỗi và hoán vị mảng. Việc bắt buộc phải ghi test cases và logs tạo thành thói quen kiểm thử phần mềm chuyên nghiệp trước khi release code.
