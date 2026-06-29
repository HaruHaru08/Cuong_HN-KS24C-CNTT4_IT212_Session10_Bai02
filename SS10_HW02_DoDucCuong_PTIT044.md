**1\. Nội Dung Prompt Tối Ưu (Cấu trúc 5 thành phần)** 

Vai trò: Hãy đóng vai trò là một Chuyên viên Phân tích Hệ thống Cao cấp (Senior System Analyst) có chuyên môn sâu về Bảo mật ứng dụng, kiến trúc mã hóa JWT và cơ chế phân quyền dựa trên vai trò (RBAC).

Mục tiêu: Viết một bản tài liệu Đặc tả Yêu cầu Chức năng (Functional Requirements \- FR) chi tiết, chặt chẽ và sẵn sàng cho môi trường sản xuất (production-ready) cho "Module Xác thực & Phân quyền" của hệ thống Shop AI.

Ngữ cảnh: Hệ thống bảo mật các API endpoint bằng JSON Web Token (JWT) và thực thi kiểm soát truy cập thông qua RBAC (với các vai trò cụ thể như Admin, Merchant, Customer). Hệ thống yêu cầu các tiêu chuẩn bảo mật cao, đảm bảo không có lỗ hổng logic hoặc các trường hợp ngoại lệ bị bỏ sót.

Ràng buộc:

1\. Tất cả các bước chức năng phải mô tả rõ ràng luồng dữ liệu di chuyển giữa Client, Security Filter (Bộ lọc bảo mật), Identity Provider (Trình xác thực) và Database (Cơ sở dữ liệu).

2\. Phải cài cắm và đặc tả chính xác hành vi xử lý cùng phản hồi của hệ thống cho 3 trường hợp bẫy dữ liệu (Edge Cases) sau:

   \- Trường hợp 1 (Chống tấn công dò mật khẩu): Người dùng nhập sai mật khẩu quá 5 lần liên tiếp.

   \- Trường hợp 2 (Quản lý phiên làm việc): Token JWT hết hạn (expired) ngay trong lúc người dùng đang thực hiện một yêu cầu API (gọi một tính năng nào đó trên ứng dụng).

   \- Trường hợp 3 (Thực thi trạng thái tài khoản): Một tài khoản đang ở trạng thái bị khóa/vô hiệu hóa (Inactive/Suspended) cố tình đăng nhập bằng đúng tên và mật khẩu.

3\. Không sử dụng các từ ngữ mơ hồ (ví dụ: thay vì ghi "phản hồi nhanh", hãy chỉ định rõ mã lỗi HTTP Status Code và sự thay đổi trạng thái trong DB).

Định dạng: Trình bày tài liệu bằng cấu trúc Markdown rõ ràng theo các mục sau:

1\. Tổng quan Module

2\. Luồng chức năng chính (Main Flow)

3\. Trường hợp ngoại lệ & Bẫy dữ liệu (Đặc tả chi tiết 3 trường hợp bắt buộc kèm HTTP Status Code và cập nhật trạng thái hệ thống)

4\. Ràng buộc bảo mật phi chức năng

**2\. Tài Liệu Functional Requirements Do AI Sinh Ra**

# TÀI LIỆU ĐẶC TẢ YÊU CẦU CHỨC NĂNG (FRS)

## MODULE: XÁC THỰC & PHÂN QUYỀN (SHOP AI SYSTEM)

## 1\. Tổng quan Module

Module Xác thực & Phân quyền (Authentication & Authorization) chịu trách nhiệm bảo vệ toàn bộ tài nguyên tài sản và API endpoints của hệ thống Shop AI. Module đảm bảo tính toàn vẹn, bảo mật dữ liệu theo cơ chế Stateless sử dụng JSON Web Token (JWT), kết hợp kiểm soát truy cập dựa trên vai trò (RBAC \- Role-Based Access Control) cho 3 nhóm đối tượng chính: `Admin`, `Merchant`, và `Customer`.

### Thành phần tham gia hệ thống:

* Client: Ứng dụng phía người dùng (Mobile App, Web Frontend).  
* Security Filter (API Gateway/Middleware): Bộ lọc bảo mật chặn mọi request đến hệ thống để kiểm tra tính hợp lệ của Token và Quyền truy cập.  
* Identity Provider (Auth Service): Dịch vụ xử lý logic xác thực, cấp phát và thu hồi Token.  
* Database (DB): Cơ sở dữ liệu lưu trữ thông tin tài khoản, trạng thái, lịch sử đăng nhập và cấu hình quyền.

## 2\. Luồng chức năng chính (Main Flow)

### 2.1. Luồng Đăng nhập & Cấp phát Token (Authentication Flow)

\[Client\] \--------------( Đăng nhập: Username/Password )-------------\> \[Security Filter\]

                                                                             │

\[Identity Provider\] \<--( Xác thực & Tạo JWT: Access/Refresh )--( Chuyển tiếp )─┘

        │

        ├──( Kiểm tra thông tin, Cập nhật Lịch sử Đăng nhập )──\> \[Database\]

        │

\[Client\] \<-------------( Phản hồi: HTTP 200 \+ Tokens )-----------------------┘

* Bước 1: Client gửi request `POST /api/v1/auth/login` chứa payload `username` và `password` qua giao thức HTTPS (TLS 1.3).  
* Bước 2: Security Filter tiếp nhận request, kiểm tra định dạng dữ liệu (Validation) và chuyển tiếp đến Identity Provider.  
* Bước 3: Identity Provider thực hiện truy vấn Database để kiểm tra:  
  * Sự tồn tại của tài khoản.  
  * So khớp Hash mật khẩu (Sử dụng thuật toán `Bcrypt` với `salt_rounds=12`).  
  * Trạng thái tài khoản (Phải là `ACTIVE`).  
* Bước 4: Nếu thông tin hợp lệ, Identity Provider thực hiện:  
  * Tạo Access Token (Thời gian sống: 15 phút, thuật toán ký: `RS256`, chứa claims: `sub`, `roles`, `exp`, `iat`).  
  * Tạo Refresh Token (Thời gian sống: 7 ngày, lưu trữ bản mã hóa Hash trong DB).  
  * Cập nhật `last_login_at` và reset `failed_login_attempts = 0` trong Database.  
* Bước 5: Hệ thống trả về Client mã `HTTP 200 OK` kèm theo dữ liệu JSON cấu trúc:  
* JSON

{

  "status": "success",

  "data": {

    "access\_token": "eyJhbGciOiJSUzI1Ni...",

    "refresh\_token": "rfr\_8jH92kL...",

    "expires\_in": 900

  }

}

*   
* 

### 2.2. Luồng Ủy quyền & Kiểm soát truy cập API (Authorization Flow với RBAC)

* Bước 1: Client gửi request kèm Header `Authorization: Bearer <access_token>` tới một API an toàn (Ví dụ: `GET /api/v1/merchant/orders`).  
* Bước 2: Security Filter chặn request và thực hiện các bước kiểm tra tuần tự (In-memory/Cache check):  
  * Kiểm tra cấu trúc Token (Chứa đủ 3 phần Header, Payload, Signature).  
  * Xác thực chữ ký số bằng Public Key của Identity Provider.  
  * Kiểm tra trường thời gian `exp` (Expiration Time) xem token còn hạn không.  
* Bước 3: Sau khi Token hợp lệ, Security Filter giải mã Payload để trích xuất danh sách `roles` (ví dụ: `["MERCHANT"]`) và so khớp với cấu hình phân quyền của Endpoint được yêu cầu (`Required Role: MERCHANT`).  
* Bước 4: \* *Trường hợp khớp quyền:* Request được chuyển tiếp xuống Microservice xử lý nghiệp vụ, truy vấn Database lấy dữ liệu và trả về cho Client với mã `HTTP 200 OK`.  
  * *Trường hợp không khớp quyền:* Security Filter chặn đứng request, không truy cập DB nghiệp vụ, lập tức trả về mã `HTTP 403 Forbidden`.

## 3\. Trường hợp ngoại lệ & Bẫy dữ liệu (Edge Cases)

### Trường hợp 1: Chống tấn công brute-force (Nhập sai mật khẩu liên tiếp \> 5 lần)

* Mô tả: Người dùng thực hiện đăng nhập liên tục nhưng sai mật khẩu nhằm mục đích dò quét tài khoản.  
* Luồng xử lý chi tiết:  
  1. Mỗi lần đăng nhập thất bại, tại Bước 3 của luồng chính, Identity Provider thực hiện lệnh UPDATE vào Database: `failed_login_attempts = failed_login_attempts + 1`.  
  2. Khi `failed_login_attempts == 5`:  
     * Database thực hiện cập nhật: `status = 'LOCKED'`, `lockout_until = CURRENT_TIMESTAMP + INTERVAL '30 MINUTES'`.  
  3. Hệ thống chặn đứng các yêu cầu đăng nhập tiếp theo của tài khoản này ngay tại tầng dữ liệu mà không cần xác thực hash password nữa (Tránh tiêu tốn tài nguyên CPU).  
* Phản hồi hệ thống (HTTP Status Code): `HTTP 423 Locked`  
* Payload phản hồi:  
* JSON

{

  "error": "ACCOUNT\_LOCKED",

  "message": "Tài khoản tạm thời bị khóa do nhập sai mật khẩu quá 5 lần. Vui lòng thử lại sau 30 phút.",

  "code": 423

}

*   
* 

### Trường hợp 2: Token JWT hết hạn (Expired) ngay khi đang thực hiện API request

* Mô tả: Client gửi một request sử dụng Access Token đã hết hạn tại thời điểm hệ thống tiếp nhận.  
* Luồng xử lý chi tiết:  
  1. Security Filter thực hiện kiểm tra `exp` claim của Access Token và phát hiện giá trị `exp` nhỏ hơn thời gian hệ thống hiện tại (`CURRENT_TIMESTAMP`).  
  2. Security Filter hủy bỏ tiến trình xử lý request, không gửi yêu cầu xuống tầng Database nghiệp vụ.  
  3. Client nhận mã lỗi, bắt buộc phải sử dụng `refresh_token` đã lưu trước đó để gọi tới endpoint `POST /api/v1/auth/refresh` nhằm lấy cặp Token mới mà không bắt người dùng đăng nhập lại (Silent Re-auth).  
* Phản hồi hệ thống (HTTP Status Code): `HTTP 401 Unauthorized`  
* Payload phản hồi:  
* JSON

{

  "error": "TOKEN\_EXPIRED",

  "message": "Access token đã hết hạn. Vui lòng làm mới token.",

  "code": 401

}

*   
* 

### Trường hợp 3: Thực thi trạng thái tài khoản (Tài khoản Inactive/Suspended cố tình đăng nhập bằng đúng thông tin)

* Mô tả: Một tài khoản đã bị Quản trị viên đưa về trạng thái khóa (`SUSPENDED` hoặc `INACTIVE`) do vi phạm chính sách, nhưng người dùng vẫn nhớ và nhập chính xác Username và Password.  
* Luồng xử lý chi tiết:  
  1. Identity Provider nhận request đăng nhập, truy vấn Database lấy bản ghi của User.  
  2. Hệ thống kiểm tra trường `status` của tài khoản trong DB trước khi kiểm tra Password. Phát hiện `status == 'SUSPENDED'` hoặc `status == 'INACTIVE'`.  
  3. Hệ thống từ chối ngay lập tức, không thực hiện giải mã hoặc đối sánh mật khẩu để tối ưu hiệu năng và ngăn chặn rò rỉ thông tin trạng thái mật khẩu.  
* Phản hồi hệ thống (HTTP Status Code): `HTTP 403 Forbidden`  
* Payload phản hồi:  
* JSON

{

  "error": "ACCOUNT\_DISABLED",

  "message": "Tài khoản của bạn đã bị vô hiệu hóa hoặc đình chỉ. Vui lòng liên hệ bộ phận hỗ trợ.",

  "code": 403

}

*   
* 

## 4\. Ràng buộc bảo mật phi chức năng (Non-Functional Security Requirements)

### 4.1. Tiêu chuẩn Mã hóa & Thuật toán

* Chữ ký JWT: Bắt buộc sử dụng thuật toán ký bất đối xứng RS256 (SHA-256 với RSA). Private Key được lưu trữ nghiêm ngặt trong AWS Secrets Manager/HashiCorp Vault để Server Auth ký Token, Public Key được expose nội bộ cho các Microservice/Security Filter giải mã.  
* Mật khẩu: Tuyệt đối không lưu mật khẩu thô hoặc mã hóa dạng đảo ngược (như AES, Base64). Bắt buộc sử dụng Bcrypt với độ phức tạp `Work Factor (Salt Rounds) = 12`.

### 4.2. Cơ chế Thu hồi Token (Token Revoking)

* Hệ thống triển khai một bảng Blacklist trên bộ nhớ đệm Redis Cache (In-memory) lưu trữ các `jti` (JWT ID) của các Token bị đăng xuất trước thời hạn hoặc bị vô hiệu hóa.  
* Security Filter khi kiểm tra JWT phải thực hiện kiểm tra chéo (O(1)) xem `jti` đó có nằm trong Redis Blacklist hay không. Thời gian sống (TTL) của bản ghi trên Redis bằng đúng thời gian còn lại của Token đó (`exp - CURRENT_TIMESTAMP`).

### 4.3. An toàn kênh truyền & Chống tấn công lặp lại (Replay Attack)

* HTTPS Only: Toàn bộ API endpoint bắt buộc phải thực thi TLS tối thiểu phiên bản 1.2 (khuyến nghị 1.3). Bật cờ `HSTS` (HTTP Strict Transport Security).  
* Cấu hình Token Cookie: Nếu Token lưu trữ ở Web Client thông qua Cookie, Cookie đó phải bắt buộc cấu hình các flag bảo mật: `HttpOnly` (chống XSS chiếm token), `Secure` (chỉ truyền qua HTTPS), và `SameSite=Strict` (chống tấn công CSRF).

