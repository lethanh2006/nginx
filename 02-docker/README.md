# Bài 2: Nginx trong Docker

Kết quả: mở được <http://127.0.0.1:8082>; xóa container rồi tạo lại vẫn ra đúng trang.

Image chứa sẵn Nginx, cấu hình ([default.conf](default.conf)) và trang web, theo công thức trong [Dockerfile](Dockerfile).

## Chạy

```bash
# Build image và chạy container (lần đầu cần tải image nền nginx:1.29-alpine)
docker compose -f 02-docker/compose.yaml up -d --build

# Kiểm tra
docker compose -f 02-docker/compose.yaml ps
curl -i http://127.0.0.1:8082/            # kỳ vọng: HTTP/1.1 200 OK
curl http://127.0.0.1:8082/whoami         # in ra ID container
docker compose -f 02-docker/compose.yaml logs --tail 5
```

Mở trình duyệt: <http://127.0.0.1:8082>.

## Thử vòng đời container

```bash
docker compose -f 02-docker/compose.yaml down      # xóa container
curl -s http://127.0.0.1:8082/ || echo "không truy cập được: container đã bị xóa"
docker compose -f 02-docker/compose.yaml up -d     # tạo lại từ image
curl http://127.0.0.1:8082/whoami                  # ID container MỚI, trang vẫn như cũ
```

## Bổ sung: tự phục hồi và nhân bản với Docker

Container của bài này tên là `nginx-demo-nginx-1`. Compose tự đặt tên theo mẫu `<tên project>-<tên service>-<số thứ tự>`. Xem bằng `docker compose -f 02-docker/compose.yaml ps`.

### 1. Mặc định: Nginx sập thì container dừng hẳn

```bash
docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' nginx-demo-nginx-1   # no: không tự chạy lại
docker compose -f 02-docker/compose.yaml exec nginx nginx -s stop           # tắt Nginx bên trong: giả lập ứng dụng sập
docker compose -f 02-docker/compose.yaml ps -a                              # STATUS: Exited (0) ...
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8082/             # 000: trang mất
docker compose -f 02-docker/compose.yaml start                              # phải tự tay chạy lại
```

Vì sao container dừng: Nginx là tiến trình chính (PID 1) của container. Tiến trình chính kết thúc thì container kết thúc theo. `ps -a` hiện cả container đã dừng; `ps` thường chỉ hiện container đang chạy.

### 2. Restart policy: để Docker tự chạy lại container

Cách nhanh, đổi ngay trên container đang chạy:

```bash
docker update --restart unless-stopped nginx-demo-nginx-1
```

Cách lâu dài: thêm một dòng vào [compose.yaml](compose.yaml) rồi chạy lại `up -d` (Compose sẽ tạo container mới theo cấu hình mới):

```yaml
services:
  nginx:
    restart: unless-stopped
```

Thử:

```bash
docker compose -f 02-docker/compose.yaml exec nginx nginx -s stop    # giả lập sập
sleep 3
docker compose -f 02-docker/compose.yaml ps                          # Up 2 seconds: Docker đã tự chạy lại
docker inspect -f 'RestartCount={{.RestartCount}}' nginx-demo-nginx-1   # RestartCount=1
curl http://127.0.0.1:8082/whoami                                    # ID KHÔNG đổi
```

ID không đổi vì Docker chạy lại **chính container cũ**, không tạo container mới. Khác với phần "Thử vòng đời container" ở trên: `down` rồi `up -d` xóa container cũ và tạo container mới, nên ID mới.

| Restart policy | Tự chạy lại khi | Ghi chú |
|---|---|---|
| `no` | Không bao giờ | Mặc định |
| `on-failure` | Tiến trình chính thoát với mã lỗi khác 0 | `nginx -s stop` thoát với mã 0 nên **không** chạy lại |
| `always` | Mỗi khi container dừng | Cả container bạn đã `docker stop` cũng chạy lại khi Docker khởi động lại (ví dụ sau khi reboot máy) |
| `unless-stopped` | Như `always`, trừ container bạn đã chủ động dừng | Hay dùng nhất |

Docker **không** tự chạy lại khi bạn chủ động dừng container (`docker stop`, `docker kill`, `docker compose stop`), kể cả với `always` hay `unless-stopped`. Muốn thử tự phục hồi thì phải làm Nginx bên trong tự tắt như lệnh `nginx -s stop` ở trên.

Trả về như cũ sau khi thử:

```bash
docker update --restart no nginx-demo-nginx-1
```

Nếu đã sửa `compose.yaml` thì xóa dòng `restart:` rồi chạy lại `up -d`.

### 3. Nhân bản: thử chạy 2 container

**Cách 1: dùng `--scale` của Compose. Lệnh này sẽ báo lỗi.**

```bash
docker compose -f 02-docker/compose.yaml up -d --scale nginx=2
```

Kỳ vọng lỗi:

```text
Bind for 127.0.0.1:8082 failed: port is already allocated
```

Container thứ 2 (`nginx-demo-nginx-2`) được tạo nhưng không chạy được, vì cả 2 container đều muốn giữ cổng 8082 của máy, mà một cổng chỉ một chương trình được giữ. Container 1 vẫn chạy bình thường. Trả về 1 bản:

```bash
docker compose -f 02-docker/compose.yaml up -d --scale nginx=1    # xóa container thứ 2
```

**Cách 2: tự chạy container thứ 2 ở một cổng khác.**

```bash
docker run -d --name nginx-demo-2 -p 127.0.0.1:8092:80 nginx-demo:1.0
docker ps --filter ancestor=nginx-demo:1.0      # 2 container từ cùng một image
curl http://127.0.0.1:8082/whoami                # ID container 1
curl http://127.0.0.1:8092/whoami                # ID container 2, khác container 1
docker rm -f nginx-demo-2                        # xóa sau khi thử (container này không thuộc Compose)
```

Cách này chạy được, nhưng hai bản sao có **2 địa chỉ khác nhau**. Không có ai đứng trước để chia request cho cả hai; muốn vậy phải tự dựng thêm một bộ cân bằng tải. Ở bài 3, Service của Kubernetes làm sẵn việc này.

### 4. Tóm tắt

| Tình huống | Docker |
|---|---|
| Nginx trong container chết | Mặc định container dừng hẳn; có restart policy thì Docker chạy lại chính container đó (ID giữ nguyên) |
| Container bị xóa | Không ai tạo lại; phải tự `up -d` (container mới, ID mới) |
| Muốn thêm bản sao | Phải tự chạy thêm container, mỗi bản một cổng, không có địa chỉ chung |

## Điểm cần nói khi demo

- `"127.0.0.1:8082:80"` trong `compose.yaml`: cổng **8082 trên máy** chuyển tới cổng **80 trong container**.
- Trang web nằm **trong image** nên container mới luôn có đúng nội dung.
- Container dùng chung kernel với máy, nhẹ hơn máy ảo.

## Dọn dẹp

```bash
docker compose -f 02-docker/compose.yaml down
```

Giữ lại image `nginx-demo:1.0`, bài 3 dùng lại. Xóa khi xong hẳn: `docker rmi nginx-demo:1.0`.

## Lỗi thường gặp

| Hiện tượng | Cách xử lý |
|---|---|
| `permission denied ... docker.sock` | User chưa thuộc nhóm `docker`: `sudo usermod -aG docker $USER`, rồi đăng xuất và đăng nhập lại |
| `port is already allocated` | Cổng 8082 đang bị dùng: `ss -ltnp \| grep 8082` |
