# cookie_session_auth — Hướng dẫn chạy & kiểm thử API (Postman)

Ứng dụng minh họa **xác thực phiên (session)** với **Express + express‑session + connect-mongo** và **MongoDB**.  
Session được lưu trong MongoDB, phía client nhận cookie **`connect.sid`** (HttpOnly). 

---

## 1) Cấu trúc & thành phần chính

- `app.js`: Khởi tạo Express, kết nối MongoDB `mongodb://127.0.0.1:27017/sessionAuth`, cấu hình `express-session` (store = MongoStore, cookie `httpOnly`, `secure=false`, `maxAge=1h`), mount route `/auth`. fileciteturn2file0
- `routes/auth.js`: Định nghĩa các endpoint **/register**, **/login**, **/logout**, **/profile**. Đăng nhập sẽ gán `req.session.userId` để nhận diện người dùng; logout huỷ session & xoá cookie `connect.sid`. fileciteturn2file3
- `models/User.js`: Mongoose model `User { username, password }`, hash mật khẩu trước khi lưu bằng **bcryptjs**, phương thức `comparePassword()` để đối chiếu khi đăng nhập. fileciteturn2file4
- `package.json`: Khai báo dependency: `express`, `express-session`, `connect-mongo`, `mongoose`, `cookie-parser`, `bcryptjs`. 

---

## 2) Yêu cầu môi trường

- **Node.js ≥ 18**
- **MongoDB** chạy cục bộ trên `127.0.0.1:27017`
- **Postman** (hoặc `curl`) để kiểm thử

Cài đặt thư viện:
```bash
npm install
```
(Phụ thuộc nằm trong `package.json`) 

---

## 3) Chạy ứng dụng

```bash
node app.js
# Console: "Server running on http://localhost:3000"
```
Ứng dụng lắng nghe cổng **3000**. 

> Lần đầu chạy, MongoDB sẽ tạo DB `sessionAuth` và collection lưu session. Cấu hình session dùng `connect-mongo` với cookie **HttpOnly** và `maxAge` 1 giờ. 
<img width="1447" height="625" alt="image" src="https://github.com/user-attachments/assets/7d6b471d-ce02-4cd7-bc05-0657d266c0d6" />

---

## 4) Hướng dẫn kiểm thử với Postman

**Base URL:** `http://localhost:3000/auth`

> Lưu ý: Hãy gửi các request **trong cùng một phiên Postman** để Postman tự lưu cookie `connect.sid`. Bạn có thể mở mục **Cookies** (góc phải trên) để kiểm tra.

### 4.1 Đăng ký tài khoản — `POST /register`
- **URL:** `http://localhost:3000/auth/register`
- **Body → raw → JSON:**
```json
{ "username": "admin", "password": "12345" }
```
- **Kết quả mong đợi:** `{"message":"User registered successfully!"}` hoặc lỗi nếu trùng username. (Mật khẩu được **hash** trước khi lưu) 
<img width="1303" height="996" alt="image" src="https://github.com/user-attachments/assets/2146283a-0077-4123-80cd-d7bc3fc69c3f" />

### 4.2 Đăng nhập — `POST /login`
- **URL:** `http://localhost:3000/auth/login`
- **Body → raw → JSON:**
```json
{ "username": "admin", "password": "12345" }
```
- **Kết quả mong đợi:** `{"message":"Login successful!"}` và Postman nhận cookie **`connect.sid`**. Trên server, `req.session.userId = <_id>` được gán để xác thực các request sau.
<img width="1277" height="980" alt="image" src="https://github.com/user-attachments/assets/852ad313-2258-43c1-9f76-614fe5c56028" />

> Nếu sai username/password sẽ trả `400` với thông báo `"Invalid username or password"`. Việc so khớp mật khẩu dùng `comparePassword()` (bcrypt). 
<img width="1279" height="999" alt="image" src="https://github.com/user-attachments/assets/79f8e3e4-26c4-4c1c-bcc2-f9bfb8fbdf12" />

### 4.3 Truy cập trang cá nhân — `GET /profile`
- **URL:** `http://localhost:3000/auth/profile`
- **Yêu cầu:** đã đăng nhập (Postman tự đính kèm cookie `connect.sid`).  
- **Kết quả mong đợi:** Trả về thông tin user (ẩn trường `password`). Nếu chưa đăng nhập → `401 Unauthorized`. 
<img width="1297" height="858" alt="image" src="https://github.com/user-attachments/assets/0703b542-37c9-4c0f-86c5-b7c4e0771b31" />

### 4.4 Đăng xuất — `GET /logout`
- **URL:** `http://localhost:3000/auth/logout`
- **Kết quả mong đợi:** `{"message":"Logout successful!"}`, session bị huỷ, cookie `connect.sid` được xoá. Sau đó gọi lại `/profile` sẽ nhận `401`. 
<img width="1286" height="818" alt="image" src="https://github.com/user-attachments/assets/1f99b26d-9ae0-4ed1-9fa1-c2d1716bcfa8" />
<img width="1244" height="437" alt="image" src="https://github.com/user-attachments/assets/53b03d80-a7e0-4279-9e55-aae7496f8532" />

---

## 5) Ghi chú bảo mật & cấu hình

- **Cookie & HTTPS:** Mặc định `secure: false` để phát triển local; khi **deploy HTTPS**, hãy đặt `secure: true`. 
- **Thời hạn phiên:** `cookie.maxAge = 1 giờ`. Bạn có thể điều chỉnh thời gian sống của cookie tại cấu hình session. 
- **Khoá bí mật:** `secret: 'mysecretkey'` là giá trị demo; khi deploy cần thay bằng **biến môi trường mạnh**. 
- **Hash mật khẩu:** Thực hiện ở hook `pre('save')` và so sánh bằng `bcrypt.compare` trong `comparePassword()`. 

---

## 6) Xử lý sự cố

- **Không lưu cookie trong Postman:** Hãy kiểm tra mục **Cookies** và chắc chắn rằng bạn gửi `/login` trước khi gọi `/profile`.  
- **`401 Unauthorized` ở `/profile`:** Session chưa được tạo hoặc cookie đã bị xoá/hết hạn. Hãy đăng nhập lại. 
- **Lỗi kết nối MongoDB:** Bảo đảm MongoDB đang chạy và URL `mongodb://127.0.0.1:27017/sessionAuth` đúng. 
- **Cổng 3000 đang bận:** Dừng tiến trình khác hoặc đổi PORT trong `app.js`. 

---

## 7) Tài liệu kỹ thuật (tham chiếu mã nguồn)

- Cấu hình server, session & cookie: `app.js`.  
- Định tuyến & luồng đăng ký/đăng nhập/đăng xuất/profile: `routes/auth.js`.   
- Mô hình người dùng & hash mật khẩu: `models/User.js`.   
- Dependencies: `package.json`. 

---

