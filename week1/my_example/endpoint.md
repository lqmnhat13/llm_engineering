# Yêu cầu của người dùng

Tôi đang viết tài liệu tự học cho học viên trong một khóa học kỹ thuật. Khóa học sử dụng Python notebook và Python module. Học viên có thể làm việc trong module Python hoặc notebook `.ipynb`, thường là bằng Cursor. Chúng tôi dùng `uv` để quản lý gói. Học viên có thể sử dụng máy Windows hoặc Mac.

Hãy viết một bài hướng dẫn đầy đủ, chi tiết về API cho người mới bắt đầu gọi API. Đến thời điểm này, học viên đã quen với HTTP và biến môi trường (chúng tôi dùng tệp `.env` cùng `load_dotenv()`).

1. **Kiến thức nền:** Định nghĩa HTTP GET và POST; giải thích “endpoint”; trình bày cách các nhà cung cấp dịch vụ đưa API đến lập trình viên thông qua các endpoint.
2. **JSON:** Nhắc lại ngắn gọn định dạng JSON và giải thích vì sao nó được dùng phổ biến trong API.
3. **Khóa API:** Giải thích khóa được sử dụng như thế nào và vì sao cần dùng.
4. **Thư viện client:** Giải thích thư viện client trong Python là gì và vì sao nó thường là một lớp bao mỏng quanh lời gọi HTTP để giúp sử dụng thuận tiện hơn.
5. **Các bước tích hợp API thông thường:** (a) đăng ký trên trang của nhà cung cấp; (b) đọc tài liệu; (c) lấy khóa API; (d) thêm khóa vào `.env`; (e) cài thư viện bằng `uv add` nếu cần; (f) import và gọi thư viện client. Thư viện sẽ gọi endpoint và tìm khóa API.
6. Kết hợp những nội dung trên trong một ví dụ dùng thư viện client của OpenAI. Lưu ý rằng cú pháp thư viện được đưa ra trong yêu cầu là:

   ```python
   openai = OpenAI()
   response = openai.chat.completions.create(model=model, messages=messages)
   print(response.choices[0].message.content)
   ```

7. Đưa thêm một ví dụ: gửi email bằng SendGrid.

Hãy viết bài hướng dẫn chặt chẽ và đầy đủ cho người dùng Windows hoặc Mac.

# Câu trả lời của ChatGPT

Đây là bài hướng dẫn tự học về API dành cho học viên làm việc với Python notebook hoặc module (thường trong Cursor), dùng `uv` để quản lý gói trên Mac hoặc Windows.

# 📘 Giới thiệu về API trong Python

Trong lập trình hiện đại, API xuất hiện ở khắp nơi. Khi lấy dữ liệu thời tiết, tạo văn bản bằng GPT hoặc gửi email, rất có thể bạn đang sử dụng API.

## ✅ Phần 1: Kiến thức nền

### 🔗 HTTP GET và POST là gì?

**HTTP** là giao thức được sử dụng trên web.

- **GET:** Lấy dữ liệu từ máy chủ. Có thể hình dung như khi bạn truy cập một trang web hoặc yêu cầu lấy dữ liệu. Ví dụ: `GET https://api.example.com/users`.
- **POST:** Gửi dữ liệu đến máy chủ, thường để tạo hoặc thay đổi một tài nguyên. Ví dụ: `POST https://api.example.com/messages`, kèm nội dung tin nhắn trong phần thân của yêu cầu.

> Mẹo ghi nhớ: GET giống như đọc; POST giống như ghi.

### 🌐 Endpoint là gì?

**Endpoint** là một URL cụ thể đại diện cho một tài nguyên hoặc một thao tác của API. Ví dụ:

```text
https://api.openai.com/v1/chat/completions
```

Endpoint này dùng để tạo một phản hồi hội thoại thông qua API của OpenAI.

Có thể hình dung endpoint như một “cánh cửa” dẫn đến một chức năng cụ thể của dịch vụ.

### 💡 Sự phát triển của API

API cho phép lập trình viên sử dụng dữ liệu và dịch vụ từ các nền tảng như:

- OpenAI: mô hình AI
- SendGrid: gửi email
- Stripe: thanh toán
- Google Maps: dữ liệu vị trí

Ngày nay, API là một cách quan trọng để các dịch vụ cung cấp chức năng cho chương trình khác sử dụng.

## 🔤 Phần 2: Nhắc lại về JSON

### 📄 JSON là gì?

**JSON** (*JavaScript Object Notation*) là định dạng văn bản dùng để biểu diễn dữ liệu có cấu trúc. Ví dụ:

```json
{
  "name": "Alice",
  "age": 25,
  "isStudent": false
}
```

- Tên thuộc tính (*key*) là chuỗi.
- Giá trị có thể là chuỗi, số, giá trị đúng/sai, danh sách hoặc đối tượng lồng nhau.
- JSON dễ đọc và được hầu hết ngôn ngữ lập trình hỗ trợ, bao gồm Python.

### 🔧 Vì sao API thường dùng JSON?

- Gọn nhẹ và dễ đọc.
- Được hỗ trợ trên nhiều nền tảng.
- Python có sẵn module `json` để làm việc với nó.

API rất thường gửi và nhận dữ liệu dưới dạng JSON.

## 🔐 Phần 3: Khóa API

### Vì sao cần khóa?

Khóa API có thể được hình dung như mật khẩu để sử dụng một dịch vụ. Khóa giúp nhà cung cấp:

- Xác định bạn là người dùng nào.
- Kiểm soát quyền truy cập, chẳng hạn giới hạn số lần gọi API hoặc tính năng trả phí.
- Theo dõi mức sử dụng và chi phí.

### Khóa được sử dụng như thế nào?

Quy trình thông thường là: **đăng ký → nhận khóa → lưu khóa trong `.env`**. Không ghi trực tiếp khóa vào mã nguồn.

Ví dụ nội dung tệp `.env`:

```dotenv
OPENAI_API_KEY=sk-abc123...
```

Sau đó, đọc khóa trong Python:

```python
import os
from dotenv import load_dotenv

load_dotenv()
api_key = os.getenv("OPENAI_API_KEY")
```

## 📦 Phần 4: Thư viện client trong Python

### Thư viện client là gì?

**Thư viện client** là một gói Python giúp bạn gọi API mà không phải tự viết toàn bộ lời gọi HTTP.

Thay vì viết:

```python
import requests

requests.post(
    "https://api.sendgrid.com/v3/mail/send",
    headers={...},
    json={...}
)
```

Bạn có thể dùng thư viện của dịch vụ:

```python
import sendgrid

sg = sendgrid.SendGridAPIClient(api_key)
sg.send(message)
```

### Vì sao nên dùng thư viện client?

- Giúp bạn không phải xử lý trực tiếp mọi chi tiết của HTTP.
- Hỗ trợ tạo header xác thực, định dạng yêu cầu và xử lý lỗi.
- Mã thường dễ đọc hơn và có thể an toàn hơn.

## 🧭 Phần 5: Các bước thông thường để sử dụng API

1. **Đăng ký** trên trang của nhà cung cấp API, chẳng hạn OpenAI hoặc SendGrid.
2. **Đọc tài liệu** để tìm các endpoint và ví dụ sử dụng.
3. **Lấy khóa API**, thường trong bảng điều khiển hoặc trang dành cho lập trình viên.
4. **Thêm khóa vào tệp `.env`** của dự án.
5. **Cài thư viện client** bằng `uv add`:

   ```bash
   uv add openai
   uv add python-dotenv
   ```

6. **Import và sử dụng thư viện client** trong mã Python. Thư viện sẽ dùng khóa của bạn để gửi yêu cầu đến endpoint.

## 🤖 Phần 6: Ví dụ dùng API OpenAI

### 1. Cài các gói cần thiết

```bash
uv add openai python-dotenv
```

### 2. Lưu khóa trong `.env`

```dotenv
OPENAI_API_KEY=sk-abc123...
```

### 3. Viết mã Python để gọi API

```python
from openai import OpenAI
from dotenv import load_dotenv
import os

load_dotenv()
openai = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))

response = openai.chat.completions.create(
    model="gpt-3.5-turbo",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "What's the capital of France?"}
    ]
)

print(response.choices[0].message.content)
```

## 📧 Phần 7: Ví dụ gửi email bằng SendGrid

### 1. Đăng ký tại [sendgrid.com](https://sendgrid.com/)

Sau đó, lấy khóa API và bật quyền **Mail Send**.

### 2. Lưu khóa trong `.env`

```dotenv
SENDGRID_API_KEY=SG.abc123...
```

### 3. Cài thư viện

```bash
uv add sendgrid python-dotenv
```

### 4. Gửi email

```python
import os
from sendgrid import SendGridAPIClient
from sendgrid.helpers.mail import Mail
from dotenv import load_dotenv

load_dotenv()

message = Mail(
    from_email='you@example.com',
    to_emails='student@example.com',
    subject='Hello from Python!',
    plain_text_content='This is a test email sent via SendGrid API.'
)

try:
    sg = SendGridAPIClient(os.getenv('SENDGRID_API_KEY'))
    response = sg.send(message)
    print(f"Status Code: {response.status_code}")
except Exception as e:
    print(f"Error: {e}")
```

## 🧠 Tóm tắt

| Khái niệm | Ý chính |
|---|---|
| API | Giao diện để chương trình tương tác với dịch vụ bên ngoài thông qua endpoint. |
| Endpoint | URL cụ thể dùng để thực hiện một thao tác, chẳng hạn GET hoặc POST. |
| JSON | Định dạng phổ biến để gửi và nhận dữ liệu qua API. |
| Khóa API | Dùng để xác thực khi truy cập API. |
| Thư viện client | Gói Python giúp gọi các endpoint của API. |
| Các bước tích hợp | Đăng ký → đọc tài liệu → lấy khóa → cài thư viện → sử dụng API. |

Nếu muốn, tôi có thể chuyển tài liệu này thành bản PDF để in hoặc Jupyter notebook để học viên thực hành.
