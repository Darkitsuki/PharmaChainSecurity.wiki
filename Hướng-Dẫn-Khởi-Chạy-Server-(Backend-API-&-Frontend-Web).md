# 🚀 Hướng Dẫn Khởi Chạy Server (Backend API & Frontend Web)

Tài liệu này hướng dẫn chi tiết các bước khởi chạy toàn bộ dịch vụ của hệ thống **PharmaChainSecurity** (gồm **Backend ASP.NET Core 8 WebApi** và **Frontend React Vite**) phục vụ môi trường phát triển (Development) và kiểm thử (Testing).

---

## 📑 Mục lục
1. [Điều kiện tiên quyết (Prerequisites)](#1-điều-kiện-tiên-quyết)
2. [Cách 1: Chạy trực tiếp trên máy (Native - Khuyên dùng cho Lập trình viên)](#2-cách-1-chạy-trực-tiếp-trên-máy-native)
3. [Cách 2: Chạy trọn gói bằng Docker Desktop (Dành cho Tester / Không cần cài SDK)](#3-cách-2-chạy-bằng-docker-desktop)
4. [Kiểm tra hoạt động & Đăng nhập hệ thống](#4-kiểm-tra-hoạt-động--đăng-nhập)
5. [Cấu hình biến môi trường nâng cao](#5-cấu-hình-biến-môi-trường-nâng-cao)
6. [Xử lý sự cố thường gặp (Troubleshooting)](#6-xử-lý-sự-cố-thường-gặp)

---

## 1. Điều kiện tiên quyết

Trước khi khởi chạy Server, hãy đảm bảo:
1. **Oracle Database 23ai** đã được bật và nạp dữ liệu thành công (Xem lại trang *[Hướng dẫn cài đặt Oracle Database](Home)*).
2. Kiểm tra container Oracle đang hoạt động bình thường:
   ```powershell
   docker ps
   # Đảm bảo container 'oracle-db' đang ở trạng thái Up (healthy) và cổng 1521 được mở

```

---

## 2. Cách 1: Chạy trực tiếp trên máy (Native)

> [!TIP]
> Phương án khuyên dùng khi lập trình vì hỗ trợ Hot Reload và Debug trực tiếp trên IDE.
> **Yêu cầu**: Đã cài đặt **.NET 8.0 SDK** và **Node.js** (v18 trở lên).

### Bước 2.1: Khởi chạy Backend WebApi (.NET 8)

1. Mở cửa sổ **PowerShell thứ nhất** tại thư mục gốc dự án.
2. Thiết lập biến môi trường kết nối database và chế độ phát triển:
```powershell
$env:ConnectionStrings__DefaultConnection = "Data Source=localhost:1521/FREEPDB1;User Id=PHARMA_ADMIN;Password=admin123;"
$env:ASPNETCORE_ENVIRONMENT = "Development"

```


3. Di chuyển vào thư mục WebApi và chạy ứng dụng:
```powershell
cd backend\PharmaSecure.WebApi
dotnet run

```


4. **Xác nhận**: Khi terminal xuất hiện các dòng thông báo sau là Backend đã sẵn sàng:
```text
Now listening on: https://localhost:55198
Now listening on: http://localhost:55199
Application started. Press Ctrl+C to shut down.

```


*(Giữ nguyên cửa sổ này để Backend duy trì hoạt động).*

---

### Bước 2.2: Khởi chạy Frontend Web (React + Vite)

1. Mở một cửa sổ **PowerShell thứ hai** tại thư mục gốc dự án.
2. Di chuyển vào thư mục frontend:
```powershell
cd frontend

```


3. Cài đặt các gói phụ thuộc (chỉ cần chạy ở lần đầu tiên):
```powershell
npm install

```


4. Khởi chạy máy chủ phát triển Vite:
```powershell
npm run dev

```


5. **Xác nhận**: Khi terminal hiển thị địa chỉ cục bộ:
```text
VITE v5.4.1  ready in 320 ms

➜  Local:   http://localhost:3000/
➜  Network: use --host to expose

```



---

## 3. Cách 2: Chạy bằng Docker Desktop

> [!NOTE]
> Phù hợp cho Tester hoặc thành viên chưa cài sẵn môi trường .NET SDK / Node.js trên máy tính.

### Bước 3.1: Build và khởi chạy Backend Container

Mở PowerShell tại thư mục gốc dự án:

```powershell
# 1. Build image cho WebApi
docker build -f deploy/docker/Dockerfile.webapi -t pharmasecure-webapi backend

# 2. Khởi chạy container WebApi kết nối cùng mạng với Oracle Database
docker run -d --name pharmasecure-webapi `
  --network pharmachainsecurity_default `
  -p 55198:8080 `
  -e ASPNETCORE_ENVIRONMENT=Development `
  -e ASPNETCORE_URLS="http://+:8080" `
  -e ConnectionStrings__DefaultConnection="Data Source=oracle-db:1521/FREEPDB1;User Id=PHARMA_ADMIN;Password=admin123;" `
  -e Jwt__SecretKey="DEV_ONLY_PHARMASECURE_JWT_SIGNING_KEY_2026_DO_NOT_DEPLOY" `
  pharmasecure-webapi

```

Kiểm tra log của Backend:

```powershell
docker logs -f pharmasecure-webapi
# Nhấn Ctrl + C để thoát khi thấy log: 'Now listening on: [http://[::]:8080](http://[::]:8080)'

```

---

### Bước 3.2: Build và khởi chạy Frontend Container

```powershell
# 1. Build image cho Frontend
docker build -f deploy/docker/Dockerfile.frontend -t pharmasecure-frontend frontend

# 2. Khởi chạy container Frontend
docker run -d --name pharmasecure-frontend `
  --network pharmachainsecurity_default `
  -p 3000:80 `
  pharmasecure-frontend

```

---

## 4. Kiểm tra hoạt động & Đăng nhập

### 4.1. Truy cập ứng dụng

Mở trình duyệt web bất kỳ và truy cập: 👉 **[http://localhost:3000](http://localhost:3000)**

### 4.2. Tài khoản thử nghiệm theo vai trò (RBAC)

Bạn có thể bấm vào các nút **Đăng nhập nhanh (Quick Demo)** trên giao diện đăng nhập hoặc nhập thủ công tài khoản kiểm thử:

| Vai trò (Role) | Tên tài khoản | Mật khẩu mặc định | Tính năng chính được phân quyền |
| --- | --- | --- | --- |
| **Chủ nhà thuốc (OWNER)** | `chunhathuoc` | `Admin@123` | Quản lý toàn bộ chi nhánh, nhân sự, danh mục thuốc, xem báo cáo doanh thu |
| **Dược sĩ bán lẻ (SALES)** | `nvbanhang_cn1` | `Admin@123` | Quầy bán lẻ POS, lập hóa đơn bán lẻ, tra cứu thông tin và số lượng tồn kho |
| **Thủ kho (WAREHOUSE)** | `nvkho_cn1` | `Admin@123` | Lập phiếu nhập kho, tiếp nhận lô thuốc từ nhà cung cấp, kiểm kê kho thuốc |

---

## 5. Cấu hình biến môi trường nâng cao

Bảng tổng hợp các biến môi trường cấu hình cho hệ thống:

| Biến môi trường | Mục đích | Giá trị mặc định khi chạy Local |
| --- | --- | --- |
| `ConnectionStrings__DefaultConnection` | Chuỗi kết nối Oracle Database | `Data Source=localhost:1521/FREEPDB1;User Id=PHARMA_ADMIN;Password=admin123;` |
| `ASPNETCORE_ENVIRONMENT` | Chế độ chạy môi trường .NET | `Development` |
| `Jwt__SecretKey` | Khóa bí mật ký token xác thực JWT | Chuỗi bí mật ngẫu nhiên tối thiểu 256 bits |
| `VITE_API_BASE_URL` | Địa chỉ Backend API cho Frontend gọi tới | `https://localhost:55198/api/v1` (hoặc `http://localhost:55198/api/v1`) |

---

## 6. Xử lý sự cố thường gặp (Troubleshooting)

> [!WARNING]
> **1. Lỗi `The term 'dotnet' is not recognized**`
> * **Nguyên nhân**: Máy tính chưa cài đặt .NET SDK hoặc biến môi trường `PATH` chưa được cập nhật sau khi cài.
> * **Khắc phục**: Tải và cài đặt [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) chính thức, khởi động lại PowerShell, hoặc chuyển sang dùng **Cách 2 (Docker)**.
> 
> 

> [!WARNING]
> **2. Frontend báo lỗi "Không thể kết nối đến máy chủ"**
> * **Nguyên nhân**: Backend chưa chạy, cổng kết nối bị chặn hoặc trình duyệt chặn chứng chỉ SSL tự ký (Self-signed Certificate) của .NET chạy trên localhost.
> * **Khắc phục**:
> 1. Kiểm tra Backend có đang chạy tại `https://localhost:55198` không.
> 2. Mở một tab mới trên trình duyệt, truy cập `https://localhost:55198/api/v1/auth/me`. Khi trình duyệt cảnh báo chứng chỉ không an toàn, chọn **Nâng cao (Advanced)** ➔ **Tiếp tục truy cập localhost (Proceed to localhost)** để cấp quyền tin cậy chứng chỉ phát triển.
> 
> 
> 
> 

> [!WARNING]
> **3. Lỗi kết nối Database `ORA-12541: TNS:no listener**`
> * **Nguyên nhân**: Container Oracle Database chưa khởi động hoàn tất hoặc đang bị dừng.
> * **Khắc phục**: Chạy `docker ps` để kiểm tra. Nếu container chưa chạy, hãy gõ `docker compose up -d` và theo dõi bằng `docker logs -f oracle-db` cho đến khi thấy log báo sẵn sàng.
> 
> 

```

---

### Gợi ý các ô khi tạo trang trên GitHub Wiki:
* **Title \***: `Hướng dẫn chạy Server` *(hoặc `Server Setup & Run`)*
* **Edit message**: `docs: thêm hướng dẫn khởi chạy Backend API và Frontend Web`
* Nhấn **`Save page`** để lưu lại.

```