
# Giới thiệu
Trong bối cảnh công nghệ thông tin ngày càng phát triển, việc xây dựng các ứng dụng có khả năng mở rộng và linh hoạt là rất cần thiết. Khóa học này sẽ giúp bạn hiểu sâu hơn về việc triển khai các dịch vụ không máy chủ (serverless) trên nền tảng AWS, sử dụng RDS PostgreSQL làm cơ sở dữ liệu, và kiểm soát tải với API Gateway.

## Thông Tin Khóa Học
Chúng tôi sẽ bắt đầu bằng việc thiết lập một mô hình CRUD (Tạo, Đọc, Cập nhật, Xóa) serverless cho ứng dụng của bạn, sử dụng RDS PostgreSQL. Bạn sẽ được hướng dẫn cách xây dựng và quản lý bốn API sau để tương tác với cơ sở dữ liệu:

- **Tạo Người Dùng Mới (Create User)**
- **Cập Nhật Thông Tin Người Dùng (Update User)**
- **Xóa Người Dùng Theo Tên Người Dùng (Delete User)**
- **Lấy Danh Sách Người Dùng Theo Tên (Get User List)**

### Tạo Bảng User
Đầu tiên, chúng ta cần tạo một bảng `users` để lưu trữ thông tin. Dưới đây là câu lệnh SQL để tạo bảng:

```sql
CREATE TABLE "users" (
    "id" bigserial,
    username character varying(50) COLLATE pg_catalog."default",
    name character varying(50) COLLATE pg_catalog."default" NOT NULL,
    phone character varying(50) COLLATE pg_catalog."default",
    PRIMARY KEY ("id")
);
```

### Cấu Trúc API
Mỗi API sẽ có đầu vào là thông tin của người dùng và đầu ra là kết quả của quá trình xử lý. Đặc biệt, bạn cần kiểm tra tính duy nhất của `username` khi tạo mới, không sử dụng ràng buộc unique của cơ sở dữ liệu.

### API Insert
- create user với username, name, phone. Phải check username tồn tại duy nhất trong table, không sử dụng unique của database
- input:
```go
{
    "requestId": {{uuid}},
    "requestTime": {{timeRPC3339}},
    "data": {
        "username": {{string}},
        "name": {{string}},
        "phone": {{string}}
    }
}
```
- output:
```go
{
    "responseId": {{requestId}},
    "responseTime": {{timeRPC3339}},
    "responseCode": {{string}},
    "responseMessage": {{string}}
}
```

### API Update
- update user by username. Thông tin update là name và phone.
- input:
```go
{
    "requestId": {{uuid}},
    "requestTime": {{timeRPC3339}},
    "data": {
        "username": {{string}},
        "name": {{string}},
        "phone": {{string}}
    }
}
```

- output:
```go
{
    "responseId": {{requestId}},
    "responseTime": {{timeRPC3339}},
    "responseCode": {{string}},
    "responseMessage": {{string}},
}
```

### API Delete
- delete user by username
- input:
```go
{
    "requestId": {{uuid}},
    "requestTime": {{timeRPC3339}},
    "data": {
        "username": {{string}}
    }
}
```

- output:
```go
{
    "responseId": {{requestId}},
    "responseTime": {{timeRPC3339}},
    "responseCode": {{string}},
    "responseMessage": {{string}},
}
```

### Tra cứu người dùng bằng POST /getusers

[Hàm xử lý](postGetUsers/postGetUsers.go) tìm theo `data.userName`. Để xem cách gửi một yêu cầu trước khi triển khai AWS, mở [RequestLab](https://requestlab.geometal.store/), chọn **Dùng ví dụ** → **Phân tích cURL** → **Gửi request**. Ví dụ có sẵn đọc thông tin phiên bản của RequestLab và trả HTTP 200.

Khi đã triển khai [API Gateway](serverless.yml), thay URL mẫu bên dưới bằng địa chỉ stage của bạn. Bạn có thể dán lệnh vào ô **Lệnh cURL** rồi chọn **Phân tích cURL** để kiểm tra phương thức, URL, headers và JSON trước khi gửi. Điền hai giá trị mẫu bằng thông tin của môi trường thử nghiệm. Nếu trình duyệt bị chặn bởi CORS, chạy lệnh trong terminal hoặc dùng RequestLab Bridge trên máy.

```bash
curl 'https://api.example.com/dev/getusers' \
  -H 'Content-Type: application/json' \
  -H 'X-Api-Key: YOUR_TEST_API_KEY' \
  -H 'X-IBM-CLIENT-SECRET: YOUR_TEST_CLIENT_SECRET' \
  --data '{"requestId":"40014042-71a9-4eed-a455-d29220543b3d","requestTime":"2026-04-01T08:30:00Z","data":{"userName":"demo"}}'
```

Nếu bảng có đúng một dòng mang tên đăng nhập `demo`, bạn sẽ nhận được phản hồi tương tự ví dụ sau. Lambda tạo `responseId` mới cho mỗi lần tra cứu.

```json
{
  "responseId": "521b8716-86f3-4d3c-bf12-dc2feae14ce6",
  "responseTime": "2026-04-01T08:30:01Z",
  "responseCode": "00",
  "responseMessage": "rows: 1",
  "data": [
    { "id": 1, "username": "demo", "name": "Nguyễn An", "phone": "0900000000" }
  ]
}
```

Thử đổi `data.userName` thành một tên chưa có trong bảng. Khi truy vấn thành công, bạn sẽ thấy `responseCode` là `"00"`, `responseMessage` là `"rows: 0"` và `data` là `null`. Nếu truy vấn trả lỗi, hàm có thể trả HTTP 200 kèm `responseCode` là `"06"`. Khi viết kiểm thử, hãy kiểm tra cả hai mã.

## Mời Tham Gia Khóa Học Nâng Cao
Sau khi hoàn thành khóa học này, bạn có thể tiếp tục tham gia vào khóa học chuyên sâu về **Ứng dụng Java Springboot xây dựng một hệ thống API RESTful chuẩn ngân hàng**. Hãy đăng ký ngay tại [mentoronline.edu.vn](https://mentoronline.edu.vn/subcribe-java-beanstalk-aws)  
