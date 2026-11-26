# Bài 1: Nginx cài trực tiếp trên Linux

Kết quả: mở được <http://127.0.0.1:8081>.

## Chạy từng bước

Chạy từ thư mục gốc dự án (`/mnt/data/nginx`). Gõ lần lượt, xem kết quả rồi mới sang bước sau.

**Bước 1. Cài Nginx.** Nếu máy đã có Nginx thì lệnh chỉ báo "đã cài", không sao.

```bash
sudo apt update && sudo apt install -y nginx
```

Kiểm tra: `systemctl is-active nginx` in `active`; <http://127.0.0.1> hiện "Welcome to nginx!" (trang mặc định, cổng 80). Chưa có gì ở cổng 8081.

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8081/   # in 000: chưa có gì nghe cổng 8081
```

**Bước 2. Đặt trang web vào thư mục riêng.** Nginx đọc file từ thư mục này.

```bash
sudo mkdir -p /srv/nginx-demo/html
sudo cp site/index.html /srv/nginx-demo/html/
ls /srv/nginx-demo/html                  # thấy index.html
```

**Bước 3. Thêm cấu hình cho Nginx.** File này bảo Nginx: nghe cổng 8081, lấy trang từ thư mục ở bước 2. Nginx tự đọc mọi file `*.conf` trong `/etc/nginx/conf.d/`.

```bash
cat 01-linux/nginx-demo.conf             # đọc nội dung trước khi chép
sudo cp 01-linux/nginx-demo.conf /etc/nginx/conf.d/nginx-demo.conf
```

**Bước 4. Kiểm tra cấu hình rồi nạp lại.** Nginx chỉ đọc cấu hình lúc khởi động hoặc khi được yêu cầu `reload`, nên bước 3 chưa có tác dụng cho tới đây.

```bash
sudo nginx -t                            # kỳ vọng: "syntax is ok" và "test is successful"
sudo systemctl reload nginx              # nếu Nginx đang tắt thì dùng: sudo systemctl start nginx
```

**Bước 5. Kiểm tra kết quả.**

```bash
curl -i http://127.0.0.1:8081/           # kỳ vọng: HTTP/1.1 200 OK và nội dung HTML
curl http://127.0.0.1:8081/whoami        # in ra tên máy
ss -ltn | grep 8081                      # chỉ nghe ở 127.0.0.1
sudo tail -n 3 /var/log/nginx/nginx-demo.access.log   # log ghi lại các request vừa gửi
```

Mở trình duyệt: <http://127.0.0.1:8081>.

## Bổ sung: tự phục hồi và nhân bản trên Linux

Phần này thử xem khi Nginx gặp sự cố trên Linux thì chuyện gì xảy ra, và "nhân bản" làm được tới đâu. Mục đích là để so sánh với Docker (bài 2) và Kubernetes (bài 3).

Các lệnh dưới đây lọc theo PID master của Nginx hệ thống, lưu trong file `/run/nginx.pid`:

```bash
M=$(cat /run/nginx.pid)      # PID master của Nginx hệ thống
```

### 1. Nginx gồm 1 master và nhiều worker

```bash
ps -o pid,ppid,user,cmd -p $M --ppid $M
```

Kỳ vọng:

```text
    PID    PPID USER     CMD
 145822       1 root     nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
 168540  145822 www-data nginx: worker process
 168541  145822 www-data nginx: worker process
 ...
```

- **Master** (chạy bằng `root`): đọc cấu hình, mở cổng, quản lý worker. Không trực tiếp phục vụ request.
- **Worker** (chạy bằng `www-data`): phục vụ request thật. Cột `PPID` của worker chính là PID của master.

Số worker do dòng `worker_processes` trong `/etc/nginx/nginx.conf` quyết định:

```bash
grep worker_processes /etc/nginx/nginx.conf     # worker_processes auto;
nproc                                           # số nhân CPU = số worker khi để auto
```

Đây là kiểu "nhân bản" duy nhất có sẵn trên một máy: nhiều worker trong cùng một Nginx, cùng nghe một cổng.

> Nếu lọc theo tên bằng `ps -C nginx`, bạn sẽ thấy thêm các master/worker khác với user lạ (ví dụ `message+`). Đó là Nginx trong container của bài 2 và trong Pod của bài 3. Container dùng chung kernel với máy nên tiến trình bên trong cũng hiện ra ở đây. Vì vậy phần này lọc theo PID master.

### 2. Worker chết: master tự tạo worker mới

```bash
ps -o pid,ppid,user,cmd -p $M --ppid $M         # chọn một PID worker bất kỳ
sudo kill -9 <PID-worker>                       # giả lập worker bị sập
ps -o pid,ppid,user,cmd -p $M --ppid $M         # có worker mới với PID mới, số worker giữ nguyên
curl -i http://127.0.0.1:8081/                  # vẫn HTTP/1.1 200 OK
sudo grep 'exited on signal' /var/log/nginx/error.log | tail -n 2
```

Kỳ vọng trong log:

```text
... [alert] 145822#145822: worker process 168540 exited on signal 9
```

Master phát hiện worker chết và tạo ngay worker mới, người dùng gần như không nhận ra. Log nằm ở `/var/log/nginx/error.log` (log chung), không nằm trong `nginx-demo.error.log`, vì đây là việc của master chứ không thuộc riêng trang web nào.

### 3. Cả Nginx sập: mặc định không tự bật lại

```bash
systemctl show nginx -p Restart                 # Restart=no: systemd không tự bật lại
sudo systemctl kill -s KILL nginx               # giết master và mọi worker: giả lập Nginx sập hẳn
sleep 1
systemctl is-active nginx                       # failed
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8081/   # 000: không còn ai nghe cổng
sudo systemctl start nginx                      # phải tự tay bật lại
```

Lệnh này tắt mọi trang mà Nginx hệ thống đang phục vụ (kể cả trang mặc định ở cổng 80). Chỉ thử trên máy lab.

### 4. Bật tự khởi động lại bằng systemd

systemd có thể tự bật lại dịch vụ khi nó sập, tương tự restart policy của Docker ở bài 2. Thêm một file cấu hình phụ (drop-in) cho dịch vụ nginx:

```bash
sudo mkdir -p /etc/systemd/system/nginx.service.d
printf '[Service]\nRestart=on-failure\nRestartSec=2\n' | sudo tee /etc/systemd/system/nginx.service.d/restart.conf
sudo systemctl daemon-reload                    # nạp lại cấu hình systemd
systemctl show nginx -p Restart                 # Restart=on-failure
```

- `Restart=on-failure`: bật lại khi dịch vụ chết bất thường (bị giết, lỗi). Không bật lại khi bạn chủ động `systemctl stop`.
- `RestartSec=2`: chờ 2 giây rồi mới bật lại.

Thử lại:

```bash
sudo systemctl kill -s KILL nginx               # giả lập sập
sleep 3
systemctl is-active nginx                       # active: systemd đã tự bật lại
systemctl show nginx -p NRestarts               # NRestarts=1: số lần đã tự bật lại
curl -i http://127.0.0.1:8081/                  # HTTP/1.1 200 OK
```

Trả về như cũ sau khi thử:

```bash
sudo rm /etc/systemd/system/nginx.service.d/restart.conf
sudo systemctl daemon-reload
systemctl show nginx -p Restart                 # Restart=no
```

### 5. Tóm tắt và giới hạn

| Tình huống | Linux trực tiếp |
|---|---|
| Worker chết | Master tự tạo worker mới (có sẵn trong Nginx) |
| Cả Nginx chết | Mặc định nằm im; bật `Restart=on-failure` thì systemd tự bật lại |
| Muốn thêm bản sao | Chỉ tăng được số worker trong một máy |

Muốn chạy Nginx trên nhiều máy, bạn phải cài và cấu hình từng máy bằng tay, rồi tự dựng một bộ cân bằng tải phía trước. Không có lệnh kiểu "cho tôi 3 bản sao". Bài 2 và bài 3 giải quyết dần việc này.

## Điểm cần nói khi demo

- `nginx -t` kiểm tra cú pháp **trước** khi nạp, tránh làm sập dịch vụ vì lỗi cấu hình.
- `reload` đọc lại cấu hình mà không ngắt kết nối; `restart` dừng rồi chạy lại.
- Nginx do hệ điều hành quản lý như một dịch vụ (`systemctl`), log nằm trong `/var/log/nginx/`.

## Dọn dẹp

```bash
sudo rm /etc/nginx/conf.d/nginx-demo.conf
sudo systemctl stop nginx          # chỉ làm nếu Nginx này cài riêng cho bài lab
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8081/ || echo "đã đóng cổng 8081"
```

## Lỗi thường gặp

| Hiện tượng | Cách xử lý |
|---|---|
| `nginx -t` báo lỗi | Đọc dòng lỗi, sửa file `/etc/nginx/conf.d/nginx-demo.conf`, chạy lại |
| `403 Forbidden` | Kiểm tra file tồn tại tại `/srv/nginx-demo/html/index.html` và đọc được: `ls -l /srv/nginx-demo/html` |
| `Address already in use` | Có chương trình khác dùng cổng 8081: `sudo ss -ltnp \| grep 8081` |
