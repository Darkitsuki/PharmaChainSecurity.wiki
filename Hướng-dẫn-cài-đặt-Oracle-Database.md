 

# 📦 Hướng Dẫn Cài Đặt & Sử Dụng Oracle Database (PharmaChainSecurity)

Tài liệu này hướng dẫn chi tiết cách thiết lập cơ sở dữ liệu **Oracle Database 23ai Free** phục vụ môi trường phát triển và kiểm thử dự án **PharmaChainSecurity**.

---

## 📑 Mục lục
1. [Thông số cấu hình mặc định](#1-thông-số-cấu-hình-mặc-định)
2. [Cách 1: Chạy bằng Docker Desktop](#2-cách-1-chạy-bằng-docker-desktop-khuyên-dùng)
3. [Cách 2: Cài đặt trực tiếp (Native / WSL2 / VPS)](#3-cách-2-cài-đặt-trực-tiếp-native--wsl2--vps)
4. [Khởi tạo User PHARMA_ADMIN & Nạp dữ liệu mẫu](#4-khởi-tạo-user-pharma_admin--nạp-dữ-liệu-mẫu)
5. [Cấu hình kết nối Backend (.NET 8)](#5-cấu-hình-kết-nối-backend-net-8)
6. [Tài khoản kiểm thử mặc định (RBAC)](#6-tài-khoản-kiểm-thử-mặc-định-rbac)
7. [Các lỗi thường gặp & Cách khắc phục](#7-các-lỗi-thường-gặp--cách-khắc-phục)

---

## 1. Thông số cấu hình mặc định

| Thông số | Giá trị cấu hình |
| :--- | :--- |
| **Database Engine** | Oracle Database 23ai Free (Container / Native) |
| **Cổng mặc định (Port)** | `1521` |
| **Pluggable Database (PDB)** | `FREEPDB1` |
| **Tài khoản quản trị (SYSDBA)** | `sys` / Mật khẩu: `StrongPassword#123` |
| **Tài khoản ứng dụng** | `PHARMA_ADMIN` / Mật khẩu: `admin123` |
| **Chuỗi kết nối (Connection String)** | `Data Source=localhost:1521/FREEPDB1;User Id=PHARMA_ADMIN;Password=admin123;` |

---

## 2. Cách 1: Chạy bằng Docker Desktop 

### Bước 2.1: Khởi động container Oracle
Mở PowerShell tại thư mục gốc của dự án và chạy:
```powershell
docker compose up -d

```

*(Nếu tải image từ Oracle Registry bị chậm hoặc đứt kết nối, bạn có thể chạy `docker pull container-registry.oracle.com/database/free:latest` trước để Docker tải lưu đệm các layer).*

### Bước 2.2: Chờ Database sẵn sàng hoạt động

Lần đầu chạy, Oracle cần khoảng **2 - 4 phút** để khởi tạo database:

```powershell
docker logs -f oracle-db

```

Khi thấy xuất hiện các dòng log sau:

```text
#########################
DATABASE IS READY TO USE!
#########################
Completed: Pluggable database FREEPDB1 opened read write

```

Nhấn tổ hợp phím **`Ctrl` + `C**` để thoát xem log. Bạn đã sẵn sàng chuyển sang **Mục 4**.

---

## 3. Cách 2: Cài đặt trực tiếp (Native / WSL2 / VPS)

### 3.1. Cài trực tiếp trên Windows

1. Truy cập trang tải chính thức: [[Oracle Database 23ai Free for Windows](https://www.oracle.com/database/technologies/free-downloads.html)](https://www.oracle.com/database/technologies/free-downloads.html).
2. Tải file `setup.exe` về máy và khởi chạy:
* Đặt mật khẩu quản trị `SYS/SYSTEM` là: `StrongPassword#123`
* Đặt PDB mặc định là `FREEPDB1` và port `1521`.


3. Sau khi cài xong, công cụ dòng lệnh `sqlplus` sẽ được tự động tích hợp vào hệ thống.

### 3.2. Cài trên Linux / Máy ảo (Ubuntu / Oracle Linux 8/9)

```bash
# 1. Cài đặt các gói phụ thuộc
curl -o oracle-database-preinstall-23ai-1.0-1.el8.x86_64.rpm [https://yum.oracle.com/repo/OracleLinux/OL8/developer/x86_64/getPackage/oracle-database-preinstall-23ai-1.0-1.el8.x86_64.rpm](https://yum.oracle.com/repo/OracleLinux/OL8/developer/x86_64/getPackage/oracle-database-preinstall-23ai-1.0-1.el8.x86_64.rpm)
sudo dnf -y localinstall oracle-database-preinstall-23ai-1.0-1.el8.x86_64.rpm

# 2. Tải và cài đặt Oracle Database 23ai Free RPM
curl -o oracle-database-free-23ai-1.0-1.el8.x86_64.rpm [https://download.oracle.com/otn-pub/otn_software/db-free/oracle-database-free-23ai-1.0-1.el8.x86_64.rpm](https://download.oracle.com/otn-pub/otn_software/db-free/oracle-database-free-23ai-1.0-1.el8.x86_64.rpm)
sudo dnf -y localinstall oracle-database-free-23ai-1.0-1.el8.x86_64.rpm

# 3. Cấu hình cơ sở dữ liệu (nhập mật khẩu StrongPassword#123 khi được hỏi)
sudo /etc/init.d/oracle-free-23ai configure

```

---

## 4. Khởi tạo User PHARMA_ADMIN & Nạp dữ liệu mẫu

### 4.1. Tạo User `PHARMA_ADMIN`

* **Nếu dùng Docker**:
```powershell
# Đăng nhập trực tiếp quyền SYSDBA trong container
docker exec -it oracle-db sqlplus / as sysdba

```


* **Nếu cài trực tiếp trên máy / Linux**:
```bash
sqlplus sys/StrongPassword#123@localhost:1521/FREEPDB1 as sysdba

```



Khi màn hình xuất hiện dấu nhắc `SQL>`, dán lần lượt các lệnh sau:

```sql
ALTER SESSION SET CONTAINER = FREEPDB1;
CREATE USER PHARMA_ADMIN IDENTIFIED BY admin123;
GRANT CONNECT, RESOURCE, DBA TO PHARMA_ADMIN;
GRANT UNLIMITED TABLESPACE TO PHARMA_ADMIN;
EXIT;

```

---

### 4.2. Nạp cấu trúc bảng (`schema.sql`) và dữ liệu mẫu (`seed.sql`)

#### ➤ Dành cho môi trường Docker:

```powershell
# 1. Sao chép file SQL từ máy chủ vào trong container
docker cp database/schema.sql oracle-db:/tmp/schema.sql
docker cp database/seed.sql oracle-db:/tmp/seed.sql

# 2. Chạy file tạo bảng (lưu ý bọc nháy đơn '@' để tránh lỗi ký tự trên PowerShell)
docker exec -it oracle-db sqlplus PHARMA_ADMIN/admin123@localhost:1521/FREEPDB1 '@/tmp/schema.sql'

# 3. Chạy file nạp dữ liệu mẫu
docker exec -it oracle-db sqlplus PHARMA_ADMIN/admin123@localhost:1521/FREEPDB1 '@/tmp/seed.sql'

```

#### ➤ Dành cho môi trường cài trực tiếp (Native):

Đứng tại thư mục gốc dự án trong PowerShell hoặc Terminal:

```bash
sqlplus PHARMA_ADMIN/admin123@localhost:1521/FREEPDB1 @database/schema.sql
sqlplus PHARMA_ADMIN/admin123@localhost:1521/FREEPDB1 @database/seed.sql

```

---

## 5. Cấu hình kết nối Backend (.NET 8)

Khi khởi chạy Backend API, bạn có thể truyền biến môi trường mà **không cần sửa đổi mã nguồn**:

* **Trên Windows PowerShell**:
```powershell
$env:ConnectionStrings__DefaultConnection = "Data Source=localhost:1521/FREEPDB1;User Id=PHARMA_ADMIN;Password=admin123;"
$env:ASPNETCORE_ENVIRONMENT = "Development"

cd backend\PharmaSecure.WebApi
dotnet run

```


* **Trên Linux / Bash**:
```bash
export ConnectionStrings__DefaultConnection="Data Source=localhost:1521/FREEPDB1;User Id=PHARMA_ADMIN;Password=admin123;"
export ASPNETCORE_ENVIRONMENT="Development"

cd backend/PharmaSecure.WebApi
dotnet run

```


* **Nếu chạy Backend bằng Docker**:
```powershell
docker run -d --name pharmasecure-webapi `
  --network pharmachainsecurity_default `
  -p 55198:8080 `
  -e ASPNETCORE_ENVIRONMENT=Development `
  -e ASPNETCORE_URLS="http://+:8080" `
  -e ConnectionStrings__DefaultConnection="Data Source=oracle-db:1521/FREEPDB1;User Id=PHARMA_ADMIN;Password=admin123;" `
  -e Jwt__SecretKey="DEV_ONLY_PHARMASECURE_JWT_SIGNING_KEY_2026_DO_NOT_DEPLOY" `
  pharmasecure-webapi

```



---

## 6. Tài khoản kiểm thử mặc định (RBAC)

Sau khi nạp xong `seed.sql`, hệ thống có sẵn các tài khoản demo tương ứng với ma trận phân quyền:

| Vai trò (Role) | Tên đăng nhập | Mật khẩu mặc định | Quyền hạn chính |
| --- | --- | --- | --- |
| **Chủ nhà thuốc (OWNER)** | `chunhathuoc` | `Admin@123` | Quản trị chi nhánh, nhân sự, danh mục thuốc, xem báo cáo doanh thu |
| **Dược sĩ bán lẻ (SALES)** | `nvbanhang_cn1` | `Admin@123` | Quầy bán lẻ POS, tra cứu tồn kho, tạo hóa đơn bán lẻ |
| **Thủ kho (WAREHOUSE)** | `nvkho_cn1` | `Admin@123` | Quản lý kho, tiếp nhận lô thuốc, lập phiếu nhập kho |

---

## 7. Các lỗi thường gặp & Cách khắc phục

> [!WARNING]
> **1. Lỗi `short read ... unexpected EOF` khi `docker compose up -d**`
> * **Nguyên nhân**: Mạng Internet quốc tế bị ngắt giữa chừng khi tải layer lớn (~3.7GB) của Oracle.
> * **Cách xử lý**: Chạy lệnh `docker pull container-registry.oracle.com/database/free:latest`. Docker có cơ chế lưu cache nên sẽ tải nối tiếp các phần còn lại cho đến khi đủ 100%.
> 
> 

> [!WARNING]
> **2. Lỗi `ORA-01017: invalid credential or not authorized` khi đăng nhập `sys**`
> * **Nguyên nhân**: Ký tự `#` trong mật khẩu `StrongPassword#123` bị PowerShell hiểu là ký tự bắt đầu comment (ghi chú).
> * **Cách xử lý**: Sử dụng lệnh `docker exec -it oracle-db sqlplus / as sysdba` để đăng nhập trực tiếp không cần nhập mật khẩu.
> 
> 

> [!WARNING]
> **3. Lỗi `Unrecognized token in source text` với ký tự `@` trên PowerShell**
> * **Nguyên nhân**: Trong PowerShell, `@` là ký tự mảng (splatting).
> * **Cách xử lý**: Bọc đường dẫn file trong dấu nháy đơn, ví dụ: `'@/tmp/schema.sql'`.
> 
> 

> [!NOTE]
> **4. Lỗi `ORA-12541: TNS:no listener` hoặc `ORA-12514: TNS:listener does not currently know of service requested**`
> * **Nguyên nhân**: Bạn kết nối quá sớm khi database vừa bật và chưa nạp xong dịch vụ `FREEPDB1`.
> * **Cách xử lý**: Dùng `docker logs -f oracle-db` và đợi đến khi xuất hiện dòng `Completed: Pluggable database FREEPDB1 opened read write`.
> 
> 

```

```