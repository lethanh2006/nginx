# Thực hành Nginx: Linux → Docker → Kubernetes

Cùng **một trang web** (`site/index.html`), chạy bằng **ba cách** trên một máy Linux Mint. Mỗi cách dùng một cổng riêng, chỉ mở trên `127.0.0.1`.

| Bài | Nginx chạy ở đâu | Địa chỉ | Hướng dẫn |
|---|---|---|---|
| 1. Linux | Cài trực tiếp, hệ điều hành quản lý | <http://127.0.0.1:8081> | [01-linux](01-linux/README.md) |
| 2. Docker | Trong container | <http://127.0.0.1:8082> | [02-docker](02-docker/README.md) |
| 3. Kubernetes | Trong Pod, cụm kind một node | <http://127.0.0.1:8083> | [03-k8s](03-k8s/README.md) |

Kịch bản trình bày khoảng 15 phút (mở đầu, rút ra từ 3 bài, demo): [DEMO.md](DEMO.md).

Trang web hiển thị **tên nơi phục vụ** (lấy từ đường dẫn `/whoami`): tên máy ở bài Linux, ID container ở bài Docker, tên Pod ở bài Kubernetes. Nhờ đó khi demo nhìn thấy ngay "ai đang trả lời".

## Khái niệm cần biết

- **Nginx**: phần mềm máy chủ web. Nhận yêu cầu HTTP từ trình duyệt và trả file HTML về.
- **Cổng (port)**: số phân biệt các dịch vụ trên cùng một máy. `127.0.0.1:8081` nghĩa là "chính máy này, cổng 8081".
- **Docker image**: gói chứa Nginx + trang web + cấu hình. **Container**: một lần chạy từ image đó. Xóa container đi, tạo lại từ image vẫn cho kết quả y hệt.
- **Kubernetes (K8s)**: hệ thống quản lý nhiều container: bạn khai báo "tôi muốn N bản sao", K8s tự giữ đúng số đó.
  - **Pod**: đơn vị chạy ứng dụng, ở đây chứa 1 container Nginx.
  - **Deployment**: khai báo "chạy image này, N Pod"; Pod chết thì tạo Pod mới.
  - **Service**: địa chỉ cố định tới các Pod, và chia request giữa chúng.
  - **kubectl**: lệnh dùng để làm việc với K8s.
  - **kind**: tạo cụm K8s local, mỗi node là một Docker container.

```text
Bài 1  Trình duyệt → :8081 → Nginx (cài trên Mint) → site/index.html
Bài 2  Trình duyệt → :8082 → Container Nginx        → site/index.html (nằm trong image)
Bài 3  Trình duyệt → :8083 → Service → Pod Nginx    → site/index.html (cùng image bài 2)
                              (trong cụm kind)
```

Bài 3 dùng lại đúng image đã build ở bài 2: **build một lần, chạy ở đâu cũng được**.

## Cấu trúc thư mục

```text
site/index.html        Trang web dùng chung
01-linux/              Cấu hình Nginx cài trực tiếp
02-docker/             Dockerfile, cấu hình Nginx, compose.yaml
03-k8s/                Cấu hình cụm kind + manifests (Deployment, Service)
DEMO.md                Kịch bản trình bày khoảng 15 phút
docs/nang-cao/         Thiết kế và kế hoạch chi tiết (probe, giới hạn tài nguyên, rollback...). Chưa cần cho bản cơ bản
```

## Yêu cầu

- Linux Mint 22.x (nền Ubuntu 24.04), cài sẵn Docker (có `docker compose`), `kind`, `kubectl`, `curl`.
- Bài 1 cần quyền `sudo` để cài Nginx.
- Chạy mọi lệnh **từ thư mục gốc dự án** (nơi có file README này).
- Chạy lần lượt và dọn từng bài khi xong để máy yếu không bị nặng.
