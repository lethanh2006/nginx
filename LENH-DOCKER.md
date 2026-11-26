# Học Docker qua bài Nginx

Mỗi lệnh được tách ra từng phần: **phần đó là gì, nghĩa là gì**. Mọi kết quả in trong file đều chạy thật trên máy này ngày 26/11/2026 (Docker 29.8.1, Docker Compose 5.5.1).

Nên học [LENH-LINUX.md](LENH-LINUX.md) trước. Phần 3 của file đó đã chứng minh trên máy: container chỉ là một tiến trình Linux được tách riêng ra.

| Phần | Học gì | Mục |
|---|---|---|
| 1 | Các câu trong note: `docker compose -f 02-docker/compose.yaml up -d --build`, so sánh với `docker run`, và các file lệnh đó dùng | 1 – 6 |
| | Tự kiểm tra | 7 |
| 2 | Kiến thức nền (đọc sau): image, container, máy ảo, các lệnh `docker` lẻ, Docker tự phục hồi tới đâu | 8 – 15 |

**Học trước** mục 1 – 7. Phần 2 đọc sau.

---

# Phần 1. Các câu trong note: Docker Compose

---

## 1. `docker compose -f 02-docker/compose.yaml up -d --build`

**Làm gì:** build image rồi tạo và chạy container, đúng như khai báo trong `compose.yaml`.

| Phần | Nghĩa |
|---|---|
| `docker compose` | Gọi Docker Compose |
| `-f 02-docker/compose.yaml` | Dùng file này. Không ghi thì Compose tìm `compose.yaml` ở thư mục đang đứng |
| `up` | Tạo những gì còn thiếu (mạng, container) rồi chạy |
| `-d` | Chạy nền, trả lại terminal ngay |
| `--build` | **Luôn build lại image** trước khi chạy. Không có thì Compose chỉ build khi chưa có image |

File `compose.yaml` mà lệnh này đọc: mục 3. Dockerfile mà `compose.yaml` trỏ tới: mục 4.

Bên trong lệnh này, Compose làm lần lượt:

| Bước | Việc | Tự làm bằng `docker` thì là |
|---|---|---|
| 1 | Build image theo `build:`, đặt tên `nginx-demo:1.0` | `docker build -f 02-docker/Dockerfile -t nginx-demo:1.0 .` |
| 2 | Tạo mạng riêng cho project tên `nginx-demo_default`, nếu chưa có | `docker network create nginx-demo_default` |
| 3 | So container đang có với khai báo: chưa có thì tạo; image hoặc cấu hình đổi thì xóa container cũ, tạo container mới; không đổi gì thì để nguyên | `docker run -d --name nginx-demo-nginx-1 --network nginx-demo_default -p 127.0.0.1:8082:80 nginx-demo:1.0` |

Chạy thử không làm thật bằng `--dry-run` (`docker compose --dry-run -f 02-docker/compose.yaml up -d --build`):

```text
 Image nginx-demo:1.0 Building
 nginx ==> ==> naming to nginx-demo:1.0
 Image nginx Built
 Container nginx-demo-nginx-1 Running
```

| Dòng | Nghĩa |
|---|---|
| `Image nginx-demo:1.0 Building` … `Built` | Bước 1: build image |
| `Container nginx-demo-nginx-1 Running` | Bước 3: image không đổi so với lần trước, nên container cũ được **giữ nguyên**, vẫn chạy |

Xem mạng Compose đã tạo: `docker network ls --filter name=nginx-demo`

```text
NETWORK ID     NAME                 DRIVER    SCOPE
74ae3a4a78e3   nginx-demo_default   bridge    local
```

| Cột | Nghĩa |
|---|---|
| `NAME` = `nginx-demo_default` | Mạng mặc định của project `nginx-demo` |
| `DRIVER` = `bridge` | Kiểu mạng ảo "cầu nối" trên một máy. Chính là card `br-74ae3a4a78e3` thấy trong `ip -br a` (LENH-LINUX mục 44) |
| `SCOPE` = `local` | Chỉ trong máy này |

---

## 2. So sánh `docker compose` và `docker run`

Để chạy đúng như `docker compose -f 02-docker/compose.yaml up -d --build`, nếu chỉ dùng lệnh `docker` thì phải gõ (`docker run` từng phần: mục 5):

```bash
docker build -f 02-docker/Dockerfile -t nginx-demo:1.0 .
docker network create nginx-demo_default
docker run -d --name nginx-demo-nginx-1 --network nginx-demo_default -p 127.0.0.1:8082:80 nginx-demo:1.0
```

| | `docker run` | `docker compose` |
|---|---|---|
| Cấu hình nằm ở đâu | Trên dòng lệnh, gõ xong là mất (trừ lịch sử shell) | Trong file `compose.yaml`, lưu được, đưa vào git được |
| Build image | Phải chạy `docker build` riêng | `up --build` làm luôn |
| Mạng | Không tự tạo, dùng mạng `bridge` mặc định | Tự tạo mạng riêng cho mỗi project |
| Gọi nhau bằng tên | Mạng mặc định không gọi nhau bằng tên được | Các dịch vụ trong cùng project gọi nhau bằng **tên dịch vụ** (ví dụ `http://nginx`) |
| Nhiều container | Mỗi container một lệnh, tự nhớ thứ tự | Khai báo hết trong một file, một lệnh `up` |
| Chạy lại khi sửa cấu hình | Phải tự `rm` container cũ rồi `run` lại | `up -d` tự nhận ra thay đổi, chỉ tạo lại container cần thiết |
| Dọn dẹp | `rm` từng container, xóa mạng | `down` xóa cả container lẫn mạng |
| Tên container | Tự đặt bằng `--name` | Tự sinh `<project>-<dịch vụ>-<số>` |
| Hợp với | Thử nhanh một container | Ứng dụng thật, nhiều container (web + database + cache…) |

Compose **không** phải thứ khác Docker: bên dưới nó vẫn gọi Docker để build, tạo mạng, tạo container. Nó chỉ thay việc gõ nhiều lệnh dài bằng một file khai báo.

---

## 3. `compose.yaml`: từng dòng

```yaml
name: nginx-demo
services:
  nginx:
    build:
      context: ..
      dockerfile: 02-docker/Dockerfile
    image: nginx-demo:1.0
    ports:
      - "127.0.0.1:8082:80"
```

| Dòng | Nghĩa |
|---|---|
| `name: nginx-demo` | Tên project. Dùng để đặt tên container, mạng |
| `services:` | Danh sách các dịch vụ (mỗi dịch vụ là một loại container) |
| `nginx:` | Tên dịch vụ |
| `build:` | Cách build image |
| `context: ..` | Context là thư mục **cha** của thư mục chứa `compose.yaml`, tức gốc dự án. Giống dấu `.` trong mục 10 |
| `dockerfile: 02-docker/Dockerfile` | Dockerfile nằm ở đâu, tính từ context |
| `image: nginx-demo:1.0` | Build xong thì đặt tên image này |
| `ports:` | Mở cổng, giống `-p` của `docker run` |
| `- "127.0.0.1:8082:80"` | Cổng 8082 trên máy (chỉ `127.0.0.1`) chuyển vào cổng 80 trong container |

Tên container do Compose đặt theo mẫu `<project>-<dịch vụ>-<số thứ tự>`, nên ra `nginx-demo-nginx-1`.

---

## 4. Dockerfile của bài: từng dòng

```dockerfile
# Build từ thư mục gốc dự án: docker build -f 02-docker/Dockerfile -t nginx-demo:1.0 .
FROM nginx:1.29-alpine
COPY 02-docker/default.conf /etc/nginx/conf.d/default.conf
COPY site/ /usr/share/nginx/html/
```

| Dòng | Nghĩa |
|---|---|
| `# …` | Chú thích, Docker bỏ qua |
| `FROM nginx:1.29-alpine` | Bắt đầu từ image có sẵn: Nginx 1.29 chạy trên Alpine Linux (một hệ điều hành rất nhỏ). Máy chưa có thì Docker tải về |
| `COPY 02-docker/default.conf /etc/nginx/conf.d/default.conf` | Chép file cấu hình của mình vào image, đè lên file mặc định. `COPY <trên máy> <trong image>` |
| `COPY site/ /usr/share/nginx/html/` | Chép thư mục trang web vào chỗ Nginx trong image đọc trang |

Không có dòng `CMD` vì image nền `nginx:1.29-alpine` đã có sẵn lệnh chạy: `nginx -g 'daemon off;'` (vì sao `daemon off`: LENH-LINUX mục 24).

File `02-docker/default.conf`:

| Dòng | Nghĩa |
|---|---|
| `listen 80;` | Nghe cổng 80 **bên trong container**. Không đụng cổng 80 của máy, vì container có mạng riêng |
| `root /usr/share/nginx/html;` | Thư mục trang web trong image |
| `index index.html;` | Vào `/` thì trả `index.html` |
| `location = /whoami { … return 200 "$hostname\n"; }` | Trả về tên máy. Trong container, tên máy là ID container |

---

## 5. Chạy container: `docker run -d --name nginx-demo-2 -p 127.0.0.1:8092:80 nginx-demo:1.0`

| Phần | Nghĩa |
|---|---|
| `docker run` | Tạo container mới từ image rồi chạy nó |
| `-d` | Chạy nền (detached), trả lại terminal ngay. Không có `-d` thì log in ra màn hình và `Ctrl+C` là dừng container |
| `--name nginx-demo-2` | Đặt tên container. Không đặt thì Docker tự đặt tên ngẫu nhiên |
| `-p 127.0.0.1:8092:80` | Mở cổng: `<IP trên máy>:<cổng trên máy>:<cổng trong container>`. Gọi `127.0.0.1:8092` trên máy là tới cổng 80 trong container |
| `nginx-demo:1.0` | Image dùng để chạy |

Các tùy chọn hay dùng khác:

| Tùy chọn | Nghĩa | Ví dụ |
|---|---|---|
| `--rm` | Dừng là tự xóa container | `docker run --rm …` |
| `-it` | `-i` giữ bàn phím, `-t` mở terminal: để gõ lệnh tương tác | `docker run -it --rm alpine sh` |
| `-e TÊN=giá_trị` | Truyền biến môi trường vào container | `-e TZ=Asia/Ho_Chi_Minh` |
| `-v <trên máy>:<trong container>` | Gắn thư mục máy vào container. Dữ liệu nằm trên máy, xóa container không mất | `-v "$(pwd)/site:/usr/share/nginx/html:ro"` (`:ro` là chỉ đọc) |
| `--restart unless-stopped` | Tiến trình chính chết thì Docker tự chạy lại container (mục 15) | |

Xóa container thử: `docker rm -f nginx-demo-2`.

---

## 6. Các lệnh Compose khác

Tất cả đều phải có `-f 02-docker/compose.yaml` (hoặc đứng trong thư mục `02-docker`).

| Lệnh | Nghĩa |
|---|---|
| `docker compose -f … ps` | Container của project này đang thế nào |
| `docker compose -f … logs --tail 5 -f` | Log của mọi container trong project |
| `docker compose -f … exec nginx sh` | Vào trong container. Gọi bằng **tên dịch vụ** `nginx`, không cần nhớ tên container |
| `docker compose -f … stop` / `start` | Dừng / bật lại, container vẫn giữ |
| `docker compose -f … down` | Dừng và **xóa** container và mạng. Image vẫn giữ |
| `docker compose -f … build` | Chỉ build image, không chạy |
| `docker compose -f … config` | In ra cấu hình sau khi Compose đọc xong. Dùng để kiểm tra file viết đúng chưa |

Kết quả `ps`:

```text
NAME                 IMAGE            COMMAND                  SERVICE   CREATED       STATUS       PORTS
nginx-demo-nginx-1   nginx-demo:1.0   "/docker-entrypoint.…"   nginx     6 hours ago   Up 6 hours   127.0.0.1:8082->80/tcp
```

Giống `docker ps`, thêm cột `SERVICE` (tên dịch vụ trong `compose.yaml`), và chỉ hiện container của project này.

Kết quả `logs --tail 2`:

```text
nginx-1  | 172.30.0.1 - - [26/Nov/2026:03:51:31 +0000] "GET /whoami HTTP/1.1" 200 13 "-" "curl/8.5.0" "-"
```

`nginx-1  |` ở đầu dòng cho biết dòng này của container nào. Có nhiều container thì log trộn chung, nhờ tiền tố này để phân biệt.

---

## 7. Tự kiểm tra

| Câu hỏi | Trả lời ngắn | Mục |
|---|---|---|
| Image khác container thế nào? | Image là gói chỉ đọc. Container là bản đang chạy của image; một image chạy được nhiều container | 8 |
| Container có phải máy ảo không? | Không. Dùng chung kernel, chỉ là tiến trình được tách riêng | 9 |
| Dấu `.` cuối lệnh `docker build` là gì? | Context: thư mục gửi cho Docker để build, `COPY` tính đường dẫn từ đây | 10 |
| `-p 127.0.0.1:8082:80` nghĩa là gì? | Cổng 8082 trên máy (chỉ nhận từ chính máy) chuyển vào cổng 80 trong container | 5 |
| `docker stop` khác `docker rm` thế nào? | `stop` dừng, container vẫn còn. `rm` xóa hẳn | 14 |
| `up -d --build` làm những gì? | Build image, tạo mạng, tạo hoặc giữ container, chạy nền | 1 |
| Image không đổi, chạy lại `up -d --build` thì container có bị tạo lại không? | Không, giữ nguyên (`Running`) | 1 |
| Compose khác `docker run` thế nào? | Cấu hình nằm trong file, tự tạo mạng, gọi nhau bằng tên, một lệnh cho nhiều container | 2 |
| Log của Nginx trong container xem ở đâu? | `docker logs` hoặc `docker compose logs` | 13, 6 |
| Docker còn thiếu gì mà phải cần Kubernetes? | Không tự tạo lại container bị xóa, không chia tải giữa nhiều bản, mọi thứ nằm trên một máy | 15 |

---

# Phần 2. Kiến thức nền (đọc sau)

Khái niệm, các lệnh `docker` lẻ, và Docker tự phục hồi tới đâu. Gặp chữ hoặc lệnh lạ ở phần trên thì tra ở đây.

---

## 8. Image, container, Dockerfile, registry

| Từ | Nghĩa | Trong bài |
|---|---|---|
| **Image** | Gói đóng sẵn, **chỉ đọc**: gồm các file của một hệ điều hành nhỏ, chương trình, cấu hình, dữ liệu. Giống một bộ cài đã cài xong | `nginx-demo:1.0` |
| **Container** | Một bản **đang chạy** của image. Một image chạy được nhiều container | `nginx-demo-nginx-1` |
| **Dockerfile** | File công thức: từ image nào, chép thêm gì vào, để làm ra image mới | `02-docker/Dockerfile` |
| **Registry** | Kho chứa image trên mạng. Mặc định là Docker Hub | `nginx:1.29-alpine` tải từ Docker Hub |
| **Tag** | Nhãn phiên bản, viết sau dấu `:` | `1.0` trong `nginx-demo:1.0`; `1.29-alpine` trong `nginx:1.29-alpine` |
| **Docker Compose** | Công cụ đọc file `compose.yaml` để build và chạy container theo khai báo | `02-docker/compose.yaml` |

Đường đi:

```text
Dockerfile  --docker build-->  image  --docker run-->  container
                                 ^
                     nginx:1.29-alpine (tải từ Docker Hub)
```

---

## 9. Container khác gì máy ảo

| | Container | Máy ảo (VM) |
|---|---|---|
| Kernel | **Dùng chung** kernel của máy. `uname -r` trong và ngoài giống hệt (LENH-LINUX mục 23) | Có kernel riêng |
| Bản chất | Tiến trình Linux + namespace (tách) + cgroup (giới hạn) (LENH-LINUX mục 26) | Cả một máy tính giả lập |
| Bật lên mất | Dưới 1 giây: `docker run --rm nginx-demo:1.0 nginx -v` trên máy này mất 0.33 giây | Phải khởi động cả một hệ điều hành |
| Nặng | Image bài này 92.6MB | Phải chứa cả hệ điều hành đầy đủ |
| Chạy được hệ điều hành khác loại không | Không. Container Linux cần kernel Linux | Có |

---

## 10. Build image: `docker build -f 02-docker/Dockerfile -t nginx-demo:1.0 .`

| Phần | Nghĩa |
|---|---|
| `docker build` | Làm ra image theo Dockerfile |
| `-f 02-docker/Dockerfile` | Dùng Dockerfile ở đường dẫn này. Không ghi thì Docker tìm file tên `Dockerfile` trong thư mục context |
| `-t nginx-demo:1.0` | Đặt tên (tag) cho image: tên `nginx-demo`, phiên bản `1.0` |
| `.` | **Context**: thư mục gửi cho Docker để build, ở đây là thư mục đang đứng (gốc dự án). Các đường dẫn trong `COPY` tính từ đây. Vì vậy `COPY site/` mới tìm thấy thư mục `site/` |

Phải đứng ở gốc dự án `/mnt/data/nginx` khi chạy lệnh này.

---

## 11. Xem image: `docker images`

| Phần | Nghĩa |
|---|---|
| `docker images` | Liệt kê image đang có trên máy (viết đầy đủ: `docker image ls`) |
| `nginx-demo` (thêm vào cuối) | Chỉ xem image tên này |

```text
IMAGE            ID             DISK USAGE   CONTENT SIZE   EXTRA
nginx-demo:1.0   f1e49f2b4d59       92.6MB           26MB   U
```

| Cột | Nghĩa |
|---|---|
| `IMAGE` | Tên:tag |
| `ID` | Mã của image |
| `DISK USAGE` | Chiếm bao nhiêu ổ đĩa khi đã giải nén |
| `CONTENT SIZE` | Kích thước bản nén, tức lượng phải tải về |
| `EXTRA` = `U` | Đang được container dùng (in use) |

---

## 12. Xem container: `docker ps`

| Phần | Nghĩa |
|---|---|
| `docker ps` | Liệt kê container **đang chạy** |
| `-a` | Liệt kê cả container **đã dừng** |
| `--filter name=nginx-demo-nginx-1` | Chỉ lấy container có tên khớp |

```text
CONTAINER ID   IMAGE            COMMAND                  CREATED       STATUS       PORTS                    NAMES
2a31510279cb   nginx-demo:1.0   "/docker-entrypoint.…"   6 hours ago   Up 6 hours   127.0.0.1:8082->80/tcp   nginx-demo-nginx-1
```

| Cột | Nghĩa |
|---|---|
| `CONTAINER ID` | Mã container. Cũng chính là tên máy bên trong container, nên `/whoami` trả về `2a31510279cb` |
| `IMAGE` | Chạy từ image nào |
| `COMMAND` | Lệnh chính (bị cắt bớt). Đầy đủ là `/docker-entrypoint.sh nginx -g 'daemon off;'` |
| `CREATED` | Tạo cách đây bao lâu |
| `STATUS` | `Up …` đang chạy. `Exited (mã) …` đã dừng, kèm mã thoát |
| `PORTS` | `127.0.0.1:8082->80/tcp`: cổng 8082 trên máy chuyển vào cổng 80 trong container |
| `NAMES` | Tên container |

---

## 13. Xem log, vào trong container

### `docker logs --tail 2 -f nginx-demo-nginx-1`

| Phần | Nghĩa |
|---|---|
| `docker logs` | Xem những gì container in ra màn hình. Nginx trong image ghi log ra màn hình chứ không ghi file |
| `--tail 2` | Chỉ lấy 2 dòng cuối |
| `-f` | Đứng chờ dòng mới (như `tail -f`). Thoát bằng `Ctrl+C` |
| `nginx-demo-nginx-1` | Container nào |

```text
172.30.0.1 - - [26/Nov/2026:03:51:31 +0000] "GET /whoami HTTP/1.1" 200 13 "-" "curl/8.5.0" "-"
```

Cách đọc dòng log giống LENH-LINUX mục 6. Khác ở chỗ: giờ `+0000` (giờ quốc tế, chậm hơn giờ VN 7 tiếng), và người gọi là `172.30.0.1`, địa chỉ mạng ảo của Docker.

### `docker exec -it nginx-demo-nginx-1 sh`

| Phần | Nghĩa |
|---|---|
| `docker exec` | Chạy một lệnh **bên trong** container đang chạy |
| `-it` | Mở terminal tương tác để gõ tiếp |
| `nginx-demo-nginx-1` | Container nào |
| `sh` | Lệnh chạy: mở shell. Image Alpine không có `bash`, chỉ có `sh` |

Vào rồi thì gõ lệnh Linux như bình thường (`ls`, `cat`, `ps`). Gõ `exit` để ra. Chạy một lệnh rồi ra luôn: `docker exec nginx-demo-nginx-1 nginx -t`.

---

## 14. Dừng, bật, xóa

| Lệnh | Từng phần | Nghĩa |
|---|---|---|
| `docker stop nginx-demo-2` | `stop`: dừng | Gửi tín hiệu tắt êm, chờ 10 giây, chưa tắt thì giết. Container còn đó, `docker ps -a` vẫn thấy |
| `docker start nginx-demo-2` | `start`: bật lại | Bật lại **chính container cũ**, ID giữ nguyên |
| `docker restart nginx-demo-2` | | Dừng rồi bật |
| `docker rm nginx-demo-2` | `rm`: xóa container | Phải dừng trước. `-f` để xóa luôn khi đang chạy |
| `docker rmi nginx-demo:1.0` | `rmi`: xóa image | Phải xóa hết container dùng image đó trước |
| `docker pull nginx:1.29-alpine` | `pull`: tải image | Tải từ registry về trước, không chạy |

---

## 15. Những gì Docker làm được và chưa làm được

Chi tiết từng bước thử ở [02-docker/README.md](02-docker/README.md), phần "Bổ sung".

| Tình huống | Docker làm gì |
|---|---|
| Nginx trong container chết | Mặc định container dừng hẳn. Đặt `restart: unless-stopped` thì Docker chạy lại **chính container đó** (ID giữ nguyên) |
| Container bị xóa | Không ai tạo lại. Phải tự `up -d`, ra container mới, ID mới |
| Muốn 2 bản cùng lúc | `--scale nginx=2` báo lỗi `port is already allocated`, vì hai container cùng đòi cổng 8082 của máy. Phải tự chạy bản thứ 2 ở cổng khác |
| Chia request cho nhiều bản | Không có sẵn. Phải tự dựng thêm bộ cân bằng tải |
| Máy tắt | Mọi container dừng, vì tất cả nằm trên một máy |

| Restart policy | Tự chạy lại khi |
|---|---|
| `no` | Không bao giờ. Mặc định, và là cái bài này đang dùng |
| `on-failure` | Tiến trình chính thoát với mã lỗi (khác 0) |
| `always` | Mỗi khi container dừng |
| `unless-stopped` | Như `always`, trừ khi chính bạn đã dừng nó. Hay dùng nhất |

Những phần chưa làm được ở bảng trên chính là lý do có Kubernetes: xem [LENH-K8S.md](LENH-K8S.md).
