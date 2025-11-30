### Nhóm 14

## Thành viên nhóm gồm:

- Đào Duy Quyền - 22810310231
- Trần Gia Thành - 22810310238
- Nguyễn Hoàng Thanh Tùng - 22810310248

# Hệ Thống Bỏ Phiếu Phi Tập Trung Sử Dụng Ethereum Blockchain

Hệ thống bỏ phiếu phi tập trung (Decentralized Voting System) được xây dựng trên nền tảng **Ethereum Blockchain**, nhằm tạo ra một quy trình bầu chọn **minh bạch – bảo mật – không thể chỉnh sửa**.  
Nhờ công nghệ blockchain, mọi phiếu bầu đều được ghi lại trên chuỗi khối, đảm bảo **toàn vẹn dữ liệu**, loại bỏ gian lận và cho phép người dùng bỏ phiếu từ xa một cách an toàn.

## ✨ Tính năng chính

- ✔️ Sử dụng **JWT** để xác thực và phân quyền người bỏ phiếu.
- ✔️ Dữ liệu bỏ phiếu được lưu trữ trên **Ethereum blockchain**, chống chỉnh sửa.
- ✔️ Quy trình bỏ phiếu hoàn toàn **phi tập trung**, không cần bên trung gian.
- ✔️ **Trang quản trị (Admin panel)** cho phép:
  - Quản lý ứng viên
  - Thiết lập thời gian bỏ phiếu
  - Theo dõi kết quả
- ✔️ Giao diện **dễ dùng, trực quan**, giúp người dùng bỏ phiếu và xem thông tin ứng viên dễ dàng.

## 📦 Yêu cầu môi trường

- Node.js (18.14.0)
- Metamask
- Python 3.11
- FastAPI
- MySQL (cổng 3306)
- Ganache
- Truffle

## 🚀 Hướng dẫn cài đặt

### 1️⃣ Clone dự án

```
git clone https://github.com/GTee2004/BlockChain.git
cd BlockChain
```

### 2️⃣ Cài đặt Ganache

Tải tại: https://trufflesuite.com/ganache/

- Tạo workspace **development**
- Chọn `ADD PROJECT` → thêm `truffle-config.js`

### 3️⃣ Cài đặt Metamask

- Tải tại: https://metamask.io/download/
- Tạo ví mới / import ví từ Ganache

### 4️⃣ Thêm mạng Metamask

Network Name: Localhost 7575  
RPC URL: http://localhost:7545  
Chain ID: 1337  
Symbol: ETH

### 5️⃣ Cấu hình MySQL

Tạo database: **voter_db**

```
CREATE TABLE voters (
    voter_id VARCHAR(36) PRIMARY KEY NOT NULL,
    role ENUM('admin', 'user') NOT NULL,
    password VARCHAR(255) NOT NULL
);
```

### 6️⃣ Cài đặt Truffle

```
npm install -g truffle
```

### 7️⃣ Cài đặt Node packages

```
npm install
```

### 8️⃣ Cài đặt thư viện Python

```
pip install fastapi mysql-connector-python pydantic python-dotenv uvicorn uvicorn[standard] PyJWT
```

---

# ▶️ Chạy dự án

### ⚠️ Cập nhật DB trong file:

```
./Database_API/.env
```

### 1️⃣ Mở Ganache

### 2️⃣ Compile contract

```
truffle console
compile
.exit
```

### 3️⃣ Bundle JavaScript

```
browserify ./src/js/app.js -o ./src/dist/app.bundle.js
```

### 4️⃣ Chạy Node server

```
node index.js
```

### 5️⃣ Chạy API FastAPI

```
cd Database_API
uvicorn main:app --reload --host 127.0.0.1
```

### 6️⃣ Deploy contract

```
truffle migrate
```

---

# 🎉 Hoàn tất

Ứng dụng chạy tại:  
👉 http://localhost:8080/

![](./public/login.jpg)
![](./public/admin.jpg)
![](./public/index.jpg)
