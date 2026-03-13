## Chatbot chăn nuôi Rasa (tiếng Việt)

Chatbot này hỗ trợ bà con **tư vấn chăn nuôi lợn, gà, vịt** bằng tiếng Việt:

- **Chẩn đoán bệnh tham khảo** dựa trên triệu chứng mô tả.
- **Tư vấn thuốc thú y** (tác dụng, liều dùng tham khảo, lưu ý).
- **Tư vấn dinh dưỡng/khẩu phần** cho các giai đoạn nuôi khác nhau.

Toàn bộ logic hội thoại được xây dựng bằng **Rasa Open Source 3.x** với custom actions đọc dữ liệu từ các file JSON trong thư mục `data/knowledge`.

---

## 1. Yêu cầu hệ thống

- **Python**: khuyến nghị 3.8–3.10 (project hiện đang chạy với Python 3.9).
- Hệ điều hành: Windows (đã test trên Windows 10/11).
- Đã cài **PowerShell** (mặc định có sẵn trên Windows).

---

## 2. Cài đặt môi trường (chỉ làm 1 lần)

Mở PowerShell và chuyển vào thư mục project:

```powershell
cd D:\DMEO
```

### 2.1. Tạo và kích hoạt virtualenv

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Sau khi kích hoạt thành công, bạn sẽ thấy tên môi trường hiện ở đầu dòng lệnh (ví dụ: `(.venv)`).

### 2.2. Cài dependencies

```powershell
pip install --upgrade pip
pip install -r requirements.txt
```

File `requirements.txt` bao gồm:

- `rasa==3.6.20`
- `rasa-sdk==3.6.2`
- `underthesea==1.3.5`

Lệnh trên sẽ cài đầy đủ Rasa, Rasa SDK và thư viện xử lý tiếng Việt.

---

## 3. Train model Rasa

Từ thư mục `D:\DMEO` (vẫn đang ở trong virtualenv):

```powershell
cd D:\DMEO
.\.venv\Scripts\Activate.ps1
rasa train
```

Nếu train thành công, thư mục `models` sẽ có file `.tar.gz` mới, ví dụ:

```text
models\
  20260313-101251-buoyant-barbel.tar.gz
```

---

## 4. Chạy chatbot (2 cửa sổ terminal)

Sau khi đã train xong, mỗi lần muốn chạy chatbot bạn làm theo các bước sau.

### 4.1. Cửa sổ 1 – chạy **action server**

Mở **cửa sổ PowerShell thứ nhất**:

```powershell
cd D:\DMEO
.\.venv\Scripts\Activate.ps1
rasa run actions
```

Giữ cửa sổ này **mở suốt** (không được tắt), vì đây là server xử lý các custom action:

- `action_lookup_thuoc`
- `action_lookup_benh`
- `action_tu_van_dinh_duong`

File cấu hình `endpoints.yml` đã trỏ sẵn tới action server:

```yaml
action_endpoint:
  url: "http://localhost:5055/webhook"
```

### 4.2. Cửa sổ 2 – chạy **Rasa server** với REST API

Mở **cửa sổ PowerShell thứ hai**:

```powershell
cd D:\DMEO
.\.venv\Scripts\Activate.ps1
python -m rasa run --enable-api --cors "*" --port 5005 --endpoints endpoints.yml
```

Lệnh này sẽ:

- Mở Rasa server trên `http://localhost:5005`.
- Bật REST API tại `/webhooks/rest/webhook`.
- Cho phép CORS `*` để file `web/chat.html` có thể gọi API trực tiếp.

Đợi đến khi console báo tương tự:

```text
Starting Rasa server on http://0.0.0.0:5005
Loading model models\2026xxxx-xxxxxx-xxxxx.tar.gz...
```

Lúc này server đã sẵn sàng nhận request.

---

## 5. Mở giao diện web và chat thử

File giao diện nằm tại:

- `web\chat.html`

Cách đơn giản nhất:

1. Bấm đúp vào `web\chat.html` hoặc mở bằng trình duyệt (Chrome/Edge/Firefox).
2. Gõ câu hỏi vào ô nhập, ví dụ:
   - `Lợn con bị tiêu chảy phải làm sao?`
   - `Liều dùng Tylosin cho lợn 50kg là bao nhiêu?`
   - `Khẩu phần ăn cho gà thịt 1 đến 3 tuần tuổi như thế nào?`
3. Nhấn **Enter** hoặc nút **Gửi** để gửi.

Giao diện sẽ gọi tới:

- `POST http://localhost:5005/webhooks/rest/webhook`

với payload:

```json
{ "sender": "web-user", "message": "câu hỏi của bạn" }
```

và hiển thị các message bot trả về.

### 5.1. Trường hợp gặp lỗi CORS

Nếu console của trình duyệt báo lỗi CORS, hãy kiểm tra:

- Bạn đã chạy đúng lệnh:

```powershell
python -m rasa run --enable-api --cors "*" --port 5005 --endpoints endpoints.yml
```

Nếu vẫn gặp lỗi, có thể chạy một web server tĩnh rồi truy cập qua HTTP:

```powershell
cd D:\DMEO
python -m http.server 8000
```

Sau đó mở trình duyệt tới:

- `http://localhost:8000/web/chat.html`

---

## 6. Một số lỗi thường gặp

### 6.1. Không có model trong thư mục `models`

- Triệu chứng: khi chạy `rasa run` báo không tìm thấy model hoặc dùng model mặc định.
- Cách xử lý: chạy lại lệnh:

```powershell
cd D:\DMEO
.\.venv\Scripts\Activate.ps1
rasa train
```

### 6.2. Bot không trả lời khi tới bước hỏi bệnh/thuốc/dinh dưỡng

- Kiểm tra **cửa sổ action server** có đang chạy không (`rasa run actions`).
- Đảm bảo không có lỗi đỏ nào trong cửa sổ action server (lỗi đọc file JSON, lỗi key, v.v.).

### 6.3. Giao diện web báo không gọi được REST API

- Kiểm tra cửa sổ Rasa server:
  - Đã chạy với `--enable-api --cors "*"` chưa?
  - Có báo đang nghe trên port `5005` không?
- Kiểm tra máy có chặn `http://localhost:5005` bởi firewall/proxy nội bộ không.

---

## 7. Phát triển thêm

Để cải thiện chatbot:

- Bổ sung ví dụ mới vào:
  - `data/nlu.yml`
  - `data/nlu_vi.yml`
- Thêm stories mới trong `data/stories.yml` nếu có luồng hội thoại khác.
- Cập nhật/phát triển thêm kiến thức trong:
  - `data/knowledge/thuoc.json`
  - `data/knowledge/benh.json`
  - `data/knowledge/dinh_duong.json`
- Sau mỗi lần chỉnh sửa dữ liệu, **hãy train lại model**:

```powershell
cd D:\DMEO
.\.venv\Scripts\Activate.ps1
rasa train
```

