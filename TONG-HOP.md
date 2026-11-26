# Tổng hợp kiến thức: Nginx từ Linux → Docker → Kubernetes

Tài liệu ôn tập cho cả dự án: khái niệm là gì, dùng để làm gì, rồi đi qua từng bài lab và so sánh chúng với nhau.

**Mục lục**

1. [Bức tranh tổng thể](#1-bức-tranh-tổng-thể)
2. [Khái niệm nền tảng](#2-khái-niệm-nền-tảng)
3. [Trang web dùng chung và `/whoami`](#3-trang-web-dùng-chung-và-whoami)
4. [Bài 1: Nginx trên Linux](#4-bài-1-nginx-cài-trực-tiếp-trên-linux)
5. [Bài 2: Nginx trong Docker](#5-bài-2-nginx-trong-docker)
6. [Bài 3: Nginx trong Kubernetes](#6-bài-3-nginx-trong-kubernetes-kind)
7. [So sánh 3 bài](#7-so-sánh-3-bài)
8. [Bảng lệnh hay dùng](#8-bảng-lệnh-hay-dùng)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Câu hỏi tự kiểm tra](#10-câu-hỏi-tự-kiểm-tra)

---

## 1. Bức tranh tổng thể

Dự án chạy **cùng một trang web** ([site/index.html](site/index.html)) bằng **ba cách**. Mỗi cách quản lý Nginx ở mức cao hơn cách trước.

| Bài | Nginx chạy ở đâu | Ai quản lý | Địa chỉ |
|---|---|---|---|
| 1. Linux | Cài thẳng lên máy | Hệ điều hành (`systemctl`) | <http://127.0.0.1:8081> |
| 2. Docker | Trong container | Docker | <http://127.0.0.1:8082> |
| 3. Kubernetes | Trong Pod, cụm kind 1 node | Kubernetes | <http://127.0.0.1:8083> |

```text
Bài 1  Trình duyệt → :8081 → Nginx (cài trên máy)   → /srv/nginx-demo/html/index.html
Bài 2  Trình duyệt → :8082 → Container Nginx (:80)  → index.html nằm trong image
Bài 3  Trình duyệt → :8083 → Node :30083 → Service → Pod Nginx (:80) → cùng image bài 2
```

Mỗi bài dùng một cổng riêng nên **ba bài chạy song song được, không đụng nhau**.

---

## 2. Khái niệm nền tảng

### 2.1. Web server và HTTP

- **HTTP** là "ngôn ngữ" giữa trình duyệt và máy chủ. Trình duyệt gửi **request** (ví dụ `GET /index.html`), máy chủ trả **response** gồm mã trạng thái và nội dung.
- **Mã trạng thái** hay gặp:

| Mã | Ý nghĩa | Trong bài lab thường do |
|---|---|---|
| `200 OK` | Thành công | Mọi thứ đúng |
| `403 Forbidden` | Không được phép đọc | Nginx không có quyền đọc file/thư mục |
| `404 Not Found` | Không có file | Sai đường dẫn `root` hoặc thiếu `index.html` |
| `000` (curl) | Không kết nối được | Không có chương trình nào nghe cổng đó |

- **Web server** là phần mềm nhận request HTTP và trả response. Nginx là một web server.

### 2.2. Nginx dùng để làm gì

**Nginx** (đọc là "engine-x") có 3 vai trò chính:

1. **Phục vụ nội dung tĩnh**: đọc file HTML, CSS, ảnh và trả về trình duyệt. *Đây là việc cả 3 bài lab làm.*
2. **Reverse proxy**: nhận request rồi chuyển tiếp cho ứng dụng phía sau (Node.js, Python...).
3. **Cân bằng tải**: chia request cho nhiều máy chủ ứng dụng.

Cấu hình Nginx gồm các khối lồng nhau:

```nginx
server {                        # một "trang web ảo"
    listen 127.0.0.1:8081;      # nghe ở địa chỉ:cổng nào
    root /srv/nginx-demo/html;  # thư mục chứa file web
    index index.html;           # file mặc định khi vào "/"

    location = /whoami {        # quy tắc cho riêng đường dẫn /whoami
        default_type text/plain;
        return 200 "$hostname\n";
    }
}
```

### 2.3. Địa chỉ IP và cổng (port)

- **`127.0.0.1`** (localhost) nghĩa là chính máy đang dùng. Dịch vụ chỉ nghe ở địa chỉ này thì **máy khác không truy cập được**, an toàn cho bài lab.
- **`0.0.0.0`** nghĩa là nghe trên mọi địa chỉ, nên máy khác trong mạng truy cập được.
- **Cổng (port)** là con số phân biệt các dịch vụ trên cùng một máy, giống số phòng trong một tòa nhà. Một cổng chỉ một chương trình được nghe; chương trình thứ hai sẽ báo lỗi `Address already in use`.
- **Ánh xạ cổng (port mapping)**: chuyển kết nối từ cổng này sang cổng khác. Bài 2 và 3 dùng việc này vì Nginx bên trong luôn nghe cổng 80.

### 2.4. Docker

| Khái niệm | Là gì | Ví dụ trong bài |
|---|---|---|
| **Image** | Gói "đóng băng" chứa phần mềm + cấu hình + dữ liệu cần để chạy | `nginx-demo:1.0` = Nginx + `default.conf` + `index.html` |
| **Container** | Một lần chạy từ image, môi trường được cô lập | Một Nginx đang phục vụ ở cổng 8082 |
| **Dockerfile** | Công thức tạo image | 3 dòng: `FROM`, `COPY`, `COPY` |
| **Docker Compose** | File YAML khai báo cách chạy container, thay cho gõ lệnh dài | [compose.yaml](02-docker/compose.yaml) |
| **Tag** | Nhãn phiên bản của image | `:1.0`, `:1.29-alpine` |

**Image và container** giống như **khuôn bánh và cái bánh**: một khuôn làm ra nhiều bánh y hệt nhau, bánh hỏng thì làm cái mới từ khuôn.

**Container khác máy ảo:** container dùng chung kernel của máy thật nên nhẹ và khởi động trong vài giây. Máy ảo có hệ điều hành riêng nên nặng hơn nhiều.

**Docker giải quyết vấn đề gì?** "Chạy được trên máy tôi nhưng không chạy trên máy anh". Image chứa đủ mọi thứ nên chạy ở đâu cũng giống nhau: **build một lần, chạy ở đâu cũng được**.

### 2.5. Kubernetes (K8s)

**Kubernetes** quản lý nhiều container theo kiểu **khai báo trạng thái mong muốn**. Bạn nói "tôi muốn 2 bản sao Nginx", K8s liên tục kiểm tra và tự sửa để thực tế khớp với khai báo.

| Thành phần | Là gì |
|---|---|
| **Cluster (cụm)** | Toàn bộ môi trường K8s |
| **Node** | Một máy (thật, ảo, hoặc container) trong cụm, nơi Pod chạy |
| **Control plane** | "Bộ não" của cụm: lưu khai báo, theo dõi và ra lệnh |
| **Pod** | Đơn vị nhỏ nhất K8s chạy; ở đây chứa 1 container Nginx |
| **Deployment** | Khai báo "chạy image X, giữ N Pod". Pod chết thì tạo Pod mới |
| **ReplicaSet** | Do Deployment tự tạo, trực tiếp giữ đúng số Pod |
| **Replica** | Một bản sao Pod |
| **Service** | Địa chỉ cố định đứng trước các Pod, chia request cho chúng |
| **Label / Selector** | Nhãn gắn lên Pod / bộ lọc để Deployment và Service tìm Pod của mình |
| **Manifest** | File YAML mô tả tài nguyên K8s |
| **kubectl** | Lệnh để nói chuyện với cụm K8s |
| **Context** | "Đang nói chuyện với cụm nào" trong kubectl |
| **kind** | Công cụ tạo cụm K8s trên máy local, mỗi node là một container Docker |

**Kubernetes giải quyết vấn đề gì?** Docker chạy container, nhưng container chết thì phải tự chạy lại, muốn thêm bản sao thì phải tự làm. K8s tự lo những việc đó:

- **Tự phục hồi**: Pod chết, K8s tạo Pod mới.
- **Nhân bản**: đổi một con số `replicas` là có thêm Pod.
- **Địa chỉ ổn định**: Pod đổi tên, đổi IP liên tục, nhưng Service thì giữ nguyên.

### 2.6. Mỗi bước giải quyết thêm điều gì

| Cách chạy | Làm được | Vẫn còn vướng |
|---|---|---|
| Linux trực tiếp | Chạy web đơn giản, trực tiếp | Cài đặt và cấu hình bằng tay, khó lặp lại y hệt trên máy khác |
| Docker | Đóng gói, chạy giống nhau ở mọi nơi, thay container dễ | Container chết không tự lên lại; tự quản lý nhiều bản sao rất mệt |
| Kubernetes | Tự phục hồi, nhân bản, địa chỉ cố định, chia tải | Phức tạp hơn, tốn tài nguyên hơn (có control plane riêng) |

---

## 3. Trang web dùng chung và `/whoami`

Cả 3 bài dùng chung [site/index.html](site/index.html). Ô **"Được phục vụ bởi: ..."** không do ai đặt tên mà **tự in ra** qua 3 bước:

1. JavaScript trong trang gọi `fetch('/whoami')` rồi điền kết quả vào ô.
2. Nginx trả về biến có sẵn `$hostname` (tên máy nơi Nginx đang chạy).
3. Mỗi môi trường tự cấp một hostname khác nhau:

| Bài | Hostname là | Ví dụ |
|---|---|---|
| 1. Linux | Tên máy Linux của bạn | tên máy Mint |
| 2. Docker | 12 ký tự đầu ID container, Docker tự sinh | `2a31510279cb` |
| 3. Kubernetes | Tên Pod, K8s tự sinh | `nginx-demo-565c6ddc5b-ntssr` |

Tên Pod gồm 3 phần:

```text
nginx-demo - 565c6ddc5b - ntssr
    │             │         └─ đuôi ngẫu nhiên, riêng từng Pod
    │             └─ mã băm của khuôn Pod (ReplicaSet)
    └─ tên Deployment (metadata.name trong deployment.yaml)
```

**Ý nghĩa:** nhìn ô này là biết ngay "ai đang trả lời". Pod bị thay thì tên đổi; có 2 Pod thì thấy 2 tên khác nhau.

---

## 4. Bài 1: Nginx cài trực tiếp trên Linux

**Mục tiêu:** hiểu Nginx là gì, cấu hình nằm ở đâu, nạp cấu hình thế nào. **Kết quả:** <http://127.0.0.1:8081>.

### File

[01-linux/nginx-demo.conf](01-linux/nginx-demo.conf), được chép vào `/etc/nginx/conf.d/nginx-demo.conf`:

```nginx
server {
    listen 127.0.0.1:8081;                              # chỉ máy này truy cập được
    root /srv/nginx-demo/html;                          # nơi đặt trang web
    index index.html;

    access_log /var/log/nginx/nginx-demo.access.log;    # log riêng cho bài lab
    error_log  /var/log/nginx/nginx-demo.error.log;

    location = /whoami {
        default_type text/plain;
        return 200 "$hostname\n";
    }
}
```

Nginx tự đọc **mọi file `*.conf` trong `/etc/nginx/conf.d/`**, nên chỉ cần thả file vào đó.

### Các bước

```bash
sudo apt update && sudo apt install -y nginx                          # 1. cài
sudo mkdir -p /srv/nginx-demo/html                                    # 2. tạo thư mục web
sudo cp site/index.html /srv/nginx-demo/html/
sudo cp 01-linux/nginx-demo.conf /etc/nginx/conf.d/nginx-demo.conf    # 3. thêm cấu hình
sudo nginx -t                                                         # 4. kiểm tra cú pháp
sudo systemctl reload nginx                                           #    rồi nạp lại
curl -i http://127.0.0.1:8081/                                        # 5. kiểm tra
curl http://127.0.0.1:8081/whoami
```

### Kiến thức rút ra

- **`nginx -t` luôn chạy trước khi nạp cấu hình.** Cấu hình lỗi mà nạp vào có thể làm sập cả dịch vụ.
- **`reload` khác `restart`:** `reload` đọc lại cấu hình mà không ngắt các kết nối đang có; `restart` dừng hẳn rồi chạy lại.
- Nginx là một **dịch vụ của hệ điều hành**, quản lý bằng `systemctl start | stop | reload | status nginx`.
- **Log** nằm trong `/var/log/nginx/`. Xem nhanh: `sudo tail -n 3 /var/log/nginx/nginx-demo.access.log`.
- Sửa file cấu hình **chưa có tác dụng** cho tới khi `reload`.

### Dọn dẹp

```bash
sudo rm /etc/nginx/conf.d/nginx-demo.conf
sudo nginx -t && sudo systemctl reload nginx    # đóng cổng 8081, Nginx vẫn chạy
```

Chỉ `sudo systemctl stop nginx` khi Nginx này cài riêng cho bài lab và không phục vụ gì khác. Vì 3 bài dùng 3 cổng khác nhau, **không bắt buộc dọn bài 1 trước khi làm bài 2, 3**.

---

## 5. Bài 2: Nginx trong Docker

**Mục tiêu:** đóng gói Nginx + cấu hình + trang web thành image, chạy thành container. **Kết quả:** <http://127.0.0.1:8082>.

### 3 file

**[default.conf](02-docker/default.conf):** cấu hình Nginx bên trong container.

```nginx
server {
    listen 80;                      # cổng 80 BÊN TRONG container
    root /usr/share/nginx/html;     # thư mục web chuẩn của image nginx
    index index.html;
    location = /whoami { default_type text/plain; return 200 "$hostname\n"; }
}
```

Khác bài 1: nghe cổng 80 (cổng chuẩn, container có mạng riêng nên không đụng ai) và không cần `127.0.0.1` ở đây vì việc giới hạn truy cập làm ở bước ánh xạ cổng.

**[Dockerfile](02-docker/Dockerfile):** công thức tạo image.

```dockerfile
FROM nginx:1.29-alpine                                         # image nền: Nginx trên Alpine Linux (rất nhẹ)
COPY 02-docker/default.conf /etc/nginx/conf.d/default.conf     # thay cấu hình mặc định
COPY site/ /usr/share/nginx/html/                              # chép trang web vào image
```

Đường dẫn `02-docker/...` và `site/` tính từ **thư mục gốc dự án** (gọi là **build context**).

**[compose.yaml](02-docker/compose.yaml):** cách chạy container.

```yaml
name: nginx-demo
services:
  nginx:
    build:
      context: ..                        # build context = thư mục gốc dự án
      dockerfile: 02-docker/Dockerfile
    image: nginx-demo:1.0                # tên image tạo ra
    ports:
      - "127.0.0.1:8082:80"              # máy 127.0.0.1:8082 → container :80
```

### Các bước

```bash
docker compose -f 02-docker/compose.yaml up -d --build    # build image + chạy container
docker compose -f 02-docker/compose.yaml ps               # xem trạng thái
curl http://127.0.0.1:8082/whoami                          # in ID container
docker compose -f 02-docker/compose.yaml logs --tail 5    # xem log
```

### Thử vòng đời container

```bash
docker compose -f 02-docker/compose.yaml down     # xóa container → trang mất
docker compose -f 02-docker/compose.yaml up -d    # tạo lại từ image
curl http://127.0.0.1:8082/whoami                  # ID MỚI, nội dung trang y hệt
```

### Kiến thức rút ra

- Trang web nằm **trong image**, nên container mới luôn có đúng nội dung.
- Container **dùng xong bỏ, thay thế dễ**. Thứ quan trọng là image.
- `-d` (detached) là chạy nền; `--build` là build lại image trước khi chạy.
- Ánh xạ cổng đọc là `địa-chỉ-máy:cổng-máy:cổng-container`.
- `down` xóa container và mạng, nhưng **giữ image**. Bài 3 cần image này.

### Dọn dẹp

```bash
docker compose -f 02-docker/compose.yaml down    # giữ image cho bài 3
docker rmi nginx-demo:1.0                        # chỉ khi xong hẳn cả 3 bài
```

---

## 6. Bài 3: Nginx trong Kubernetes (kind)

**Mục tiêu:** để K8s quản lý Nginx, thấy tự phục hồi và nhân bản. **Kết quả:** <http://127.0.0.1:8083>. Dùng lại image `nginx-demo:1.0` của bài 2.

### 3 file

**[kind-config.yaml](03-k8s/kind-config.yaml):** dựng cụm và mở đường vào.

```yaml
nodes:
  - role: control-plane          # 1 node, vừa điều khiển vừa chạy app
    extraPortMappings:
      - containerPort: 30083     # cổng trong node (NodePort của Service)
        hostPort: 8083           # cổng trên máy bạn
        listenAddress: "127.0.0.1"
```

Cụm kind nằm trong một container Docker, nên phải ánh xạ cổng thì máy bạn mới vào được. **Thiếu file này lúc tạo cụm thì cổng 8083 không hoạt động.**

**[deployment.yaml](03-k8s/manifests/deployment.yaml):** khai báo muốn chạy gì, bao nhiêu bản.

```yaml
kind: Deployment
metadata:
  name: nginx-demo                  # thành phần đầu của tên Pod
spec:
  replicas: 1                       # muốn 1 Pod
  selector:
    matchLabels: {app: nginx-demo}  # quản lý các Pod có nhãn này
  template:                         # khuôn để tạo Pod
    metadata:
      labels: {app: nginx-demo}     # gắn nhãn cho Pod
    spec:
      containers:
        - name: nginx
          image: nginx-demo:1.0
          imagePullPolicy: IfNotPresent   # dùng image có sẵn trong cụm, không tải từ internet
          ports:
            - containerPort: 80
```

**[service.yaml](03-k8s/manifests/service.yaml):** địa chỉ cố định trước các Pod.

```yaml
kind: Service
spec:
  type: NodePort          # mở một cổng trên node (dải 30000–32767)
  selector:
    app: nginx-demo       # gom mọi Pod có nhãn này
  ports:
    - port: 80            # cổng của Service trong cụm
      targetPort: 80      # cổng của Pod
      nodePort: 30083     # khớp containerPort trong kind-config.yaml
```

**Nhãn `app: nginx-demo` là sợi dây nối mọi thứ:** Deployment gắn nhãn lên Pod, Service tìm Pod theo nhãn.

### Đường đi của một request

```text
Trình duyệt
   │  127.0.0.1:8083
   ▼
kind-config (hostPort 8083 → containerPort 30083)
   ▼
Node :30083
   ▼
Service nginx-demo (chọn Pod theo nhãn app=nginx-demo)
   ▼
Pod :80 → Nginx → index.html
```

### Các bước

```bash
kubectl config current-context                                         # 0. ghi lại context cũ
kind create cluster --name nginx-local --config 03-k8s/kind-config.yaml  # 1. tạo cụm
alias k='kubectl --context kind-nginx-local'
k get nodes                                                            #    1 node, Ready
kind load docker-image nginx-demo:1.0 --name nginx-local               # 2. nạp image vào cụm
k apply -f 03-k8s/manifests/                                           # 3. triển khai
k rollout status deployment/nginx-demo
k get pods,svc
curl http://127.0.0.1:8083/whoami                                       # 4. in tên Pod
```

**Vì sao phải `kind load`?** Cụm kind có kho image riêng, không tự thấy image trong Docker của máy. Quên bước này, Pod sẽ báo `ErrImagePull` / `ImagePullBackOff`.

### Hai thí nghiệm

**1. Tự phục hồi:**

```bash
k delete pod -l app=nginx-demo     # xóa Pod
k get pods                         # Pod MỚI, tên khác, đã Running
curl http://127.0.0.1:8083/whoami  # tên mới, URL vẫn dùng được nhờ Service
```

Deployment thấy "khai báo 1 Pod, thực tế 0 Pod" nên tạo Pod mới ngay.

**2. Nhân bản và chia tải:**

```bash
k scale deployment/nginx-demo --replicas=2
k rollout status deployment/nginx-demo
for i in $(seq 1 20); do curl -s http://127.0.0.1:8083/whoami; done | sort | uniq -c
k scale deployment/nginx-demo --replicas=1    # trả về 1
```

Kết quả: 2 tên Pod khác nhau, số lần mỗi Pod trả lời không đều tuyệt đối (Service chia **ngẫu nhiên theo từng kết nối**).

Nên dùng vòng lặp `curl` để thấy chia tải. **Bấm F5 trên trình duyệt thường cứ ra một Pod**, vì trình duyệt giữ lại kết nối cũ (keep-alive) và Service chỉ chọn Pod khi có kết nối mới.

### Kiến thức rút ra

- **Khai báo, không ra lệnh:** bạn viết YAML mô tả trạng thái mong muốn, `kubectl apply` gửi lên, K8s tự đưa thực tế về đúng khai báo.
- **Pod là tạm thời**: tên và IP đổi liên tục. **Service là cố định**: luôn truy cập qua Service.
- **Giới hạn của bài:** 2 Pod vẫn chạy trên **cùng một máy**. Máy tắt thì cả hai cùng dừng. Đây là bài học về cách K8s quản lý Pod, chưa phải chịu lỗi cấp máy chủ.

### Dọn dẹp

```bash
kind delete cluster --name nginx-local
kubectl config use-context <context ghi ở bước 0>    # tạo cụm kind đã tự đổi context
```

Nên dọn khi xong vì cụm kind có control plane chạy liên tục, tốn CPU và RAM kể cả khi không có Pod nào.

---

## 7. So sánh 3 bài

| Tiêu chí | Bài 1: Linux | Bài 2: Docker | Bài 3: Kubernetes |
|---|---|---|---|
| Nginx chạy ở đâu | Trên máy | Trong container | Trong Pod, trong node kind |
| Ai quản lý | `systemctl` | Docker / Compose | Deployment |
| Cấu hình Nginx | `/etc/nginx/conf.d/nginx-demo.conf` | `default.conf` trong image | Như bài 2 (cùng image) |
| Trang web nằm ở | `/srv/nginx-demo/html` | Trong image | Trong image |
| Cổng Nginx nghe | 8081 | 80 (trong container) | 80 (trong Pod) |
| Cách mở ra máy | Nghe thẳng `127.0.0.1:8081` | `127.0.0.1:8082:80` | 8083 → 30083 → Service → 80 |
| `/whoami` trả về | Tên máy | ID container | Tên Pod |
| Nginx chết thì | Phải khởi động lại bằng tay | Phải chạy lại bằng tay | K8s tự tạo Pod mới |
| Thêm bản sao | Không thực tế | Phải tự làm | Đổi `replicas` |
| Độ phức tạp | Thấp | Trung bình | Cao |

---

## 8. Bảng lệnh hay dùng

### Mạng và kiểm tra

| Lệnh | Tác dụng |
|---|---|
| `curl -i http://127.0.0.1:8081/` | Gửi request, in cả header (xem mã 200/403/404) |
| `curl -s -o /dev/null -w '%{http_code}\n' URL` | Chỉ in mã trạng thái |
| `ss -ltn \| grep 808` | Xem cổng nào đang được nghe |
| `sudo ss -ltnp \| grep 8081` | Xem **chương trình nào** đang giữ cổng |

### Nginx (bài 1)

| Lệnh | Tác dụng |
|---|---|
| `sudo nginx -t` | Kiểm tra cú pháp cấu hình |
| `sudo systemctl reload nginx` | Nạp lại cấu hình, không ngắt kết nối |
| `sudo systemctl status nginx` | Xem trạng thái dịch vụ |
| `sudo tail -f /var/log/nginx/nginx-demo.error.log` | Theo dõi log lỗi |

### Docker (bài 2)

| Lệnh | Tác dụng |
|---|---|
| `docker compose -f 02-docker/compose.yaml up -d --build` | Build và chạy |
| `docker compose -f 02-docker/compose.yaml ps` | Xem container |
| `docker compose -f 02-docker/compose.yaml logs --tail 5` | Xem log |
| `docker compose -f 02-docker/compose.yaml down` | Xóa container (giữ image) |
| `docker images` | Liệt kê image |
| `docker ps` | Liệt kê container đang chạy |

### Kubernetes (bài 3, với `alias k='kubectl --context kind-nginx-local'`)

| Lệnh | Tác dụng |
|---|---|
| `kind create cluster --name nginx-local --config 03-k8s/kind-config.yaml` | Tạo cụm |
| `kind load docker-image nginx-demo:1.0 --name nginx-local` | Nạp image vào cụm |
| `k apply -f 03-k8s/manifests/` | Gửi khai báo lên cụm |
| `k get pods,svc` | Xem Pod và Service |
| `k describe pod <tên>` | Xem chi tiết và sự kiện của Pod (khi lỗi) |
| `k logs <tên-pod>` | Xem log Nginx trong Pod |
| `k delete pod -l app=nginx-demo` | Xóa Pod theo nhãn |
| `k scale deployment/nginx-demo --replicas=2` | Đổi số bản sao |
| `k rollout status deployment/nginx-demo` | Chờ triển khai xong |
| `kind delete cluster --name nginx-local` | Xóa cụm |

---

## 9. Lỗi thường gặp

| Hiện tượng | Bài | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|---|
| `nginx -t` báo lỗi | 1 | Sai cú pháp (thiếu `;`, thiếu `}`) | Đọc dòng lỗi, sửa file, chạy lại |
| `403 Forbidden` | 1 | Thiếu `index.html` hoặc Nginx không đọc được | `ls -l /srv/nginx-demo/html` |
| `Address already in use` / `port is already allocated` | 1, 2, 3 | Chương trình khác giữ cổng | `sudo ss -ltnp \| grep <cổng>` |
| `permission denied ... docker.sock` | 2 | User chưa thuộc nhóm `docker` | `sudo usermod -aG docker $USER`, đăng xuất rồi đăng nhập lại |
| Pod `ErrImagePull` / `ImagePullBackOff` | 3 | Chưa nạp image vào kind | Chạy lại `kind load docker-image ...` |
| Node `NotReady` | 3 | Cụm vừa tạo, chưa sẵn sàng | Chờ vài giây rồi `k get nodes` |
| `curl` bị từ chối ở 8083 | 3 | Pod chưa Running, hoặc tạo cụm thiếu `--config` | `k get pods`; nếu thiếu config thì xóa cụm tạo lại |

Nguyên tắc chung khi gặp lỗi: **đọc log trước khi sửa**. Bài 1 xem `/var/log/nginx/`, bài 2 xem `docker compose logs`, bài 3 xem `k describe pod` và `k logs`.

---

## 10. Câu hỏi tự kiểm tra

<details>
<summary>1. Vì sao phải chạy <code>nginx -t</code> trước <code>reload</code>?</summary>

Để phát hiện lỗi cú pháp trước. Nạp cấu hình lỗi có thể làm Nginx không phục vụ được, ảnh hưởng mọi trang web trên máy.
</details>

<details>
<summary>2. Image và container khác nhau thế nào?</summary>

Image là gói đóng băng (khuôn), container là một lần chạy từ image đó (bánh). Xóa container không mất image; tạo container mới từ image cho kết quả y hệt.
</details>

<details>
<summary>3. Trong <code>"127.0.0.1:8082:80"</code>, mỗi phần nghĩa là gì?</summary>

`127.0.0.1` là chỉ máy này truy cập được; `8082` là cổng trên máy; `80` là cổng bên trong container.
</details>

<details>
<summary>4. Vì sao Nginx trong container nghe cổng 80 mà không đụng cổng 80 của máy?</summary>

Container có mạng riêng. Cổng 80 trong container chỉ ra ngoài máy khi được ánh xạ, và ở đây nó được ánh xạ ra cổng 8082.
</details>

<details>
<summary>5. Vì sao bài 3 phải chạy <code>kind load docker-image</code>?</summary>

Cụm kind có kho image riêng, không thấy image trong Docker của máy. Image `nginx-demo:1.0` cũng không có trên internet để tải về.
</details>

<details>
<summary>6. Xóa Pod thì chuyện gì xảy ra, và vì sao URL vẫn dùng được?</summary>

Deployment thấy số Pod thực tế (0) khác khai báo (1) nên tạo Pod mới với tên khác. URL vẫn dùng được vì truy cập đi qua Service, và Service tự tìm Pod mới theo nhãn.
</details>

<details>
<summary>7. Deployment và Service tìm thấy Pod bằng cách nào?</summary>

Bằng nhãn (label). Pod được gắn `app: nginx-demo`; Deployment và Service đều có `selector` lọc theo nhãn đó.
</details>

<details>
<summary>8. Có 2 Pod rồi, máy có tắt cũng không sao đúng không?</summary>

Sai. Cả 2 Pod chạy trên cùng một máy, máy tắt thì cả hai dừng. Muốn chịu được lỗi máy chủ cần nhiều node trên nhiều máy thật.
</details>

<details>
<summary>9. Ô "Được phục vụ bởi" lấy tên từ đâu?</summary>

JavaScript gọi `/whoami`, Nginx trả về `$hostname`. Hostname do môi trường tự cấp: tên máy, ID container, hoặc tên Pod.
</details>
