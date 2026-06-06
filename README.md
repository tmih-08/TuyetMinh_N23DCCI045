# ĐỀ TÀI CUỐI KỲ: NHẬN DIỆN GIỌNG NÓI ĐIỀU KHIỂN MÁY GIẶT

### Thông tin sinh viên:
- Họ và tên: Lê Hoàng Tuyết Minh
- Mã số sinh viên: N23DCCI045
- Lớp: D23CQCI01-

---

### 1. Giới thiệu chung về bài làm
Bài này em làm hệ thống nhận diện giọng nói theo thời gian thực để phân loại các câu lệnh điều khiển máy giặt bao gồm: GIAT, VAT, XA, và TUYET MINH (kèm nhãn NOISE để bắt tiếng nhiễu nền). Mô hình đã được huấn luyện trên Edge Impulse đạt độ chính xác (Accuracy) trên 85% theo đúng yêu cầu của thầy. Sau đó em tiến hành xuất (export) mô hình ra định dạng WebAssembly để nhúng chạy trực tiếp trên trình duyệt máy tính.

### 2. Các file trong thư mục (Source code)
Trong thư mục này gồm có các file được tải về từ Edge Impulse và file giao diện web:
- `edge-impulse-standalone.wasm` và `.js`: Đây là file chứa mô hình mạng CNN đã được nén int8 và bộ trích xuất đặc trưng MFCC của em.
- `index.html`: File giao diện trang web để thầy click vào chạy demo.
- `run-impulse.js`: File xử lý gọi mô hình và nhận tín hiệu từ micro.
- `server.py`: File python dùng để mở server local chạy thử dưới máy.

### 3. Hướng dẫn chạy thử bài làm của em
Để chạy được mô hình nhận diện trực tiếp bằng mic, thầy làm theo các bước sau giúp em ạ:
- Bước 1: Tải nguyên cái thư mục này về máy tính rồi giải nén ra.
- Bước 2: Nhấp đúp chuột mở file `index.html` bằng trình duyệt Google Chrome hoặc Microsoft Edge.
- Bước 3: Khi trình duyệt hiện bảng thông báo hỏi quyền xài Micro thì thầy bấm "Cho phép" (Allow) để máy thu âm nhé.
- Bước 4: Thầy đứng trước mic đọc to, rõ ràng các từ như "GIẶT", "VẮT", "XẢ", "TUYẾT MINH". Hệ thống sẽ quét liên tục và hiện kết quả đoán kèm phần trăm (%) ngay trên màn hình luôn ạ.
