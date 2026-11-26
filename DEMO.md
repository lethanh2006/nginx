# Kịch bản trình bày: Nginx trên Linux → Docker → Kubernetes

Thời lượng khoảng 15 phút, theo thứ tự:

| Phần | Thời gian | Nội dung |
|---|---|---|
| 1. Mở đầu | 2 phút | Khái niệm ngắn gọn và sơ đồ 3 bài |
| 2. Rút ra từ 3 bài | 2 phút | Kết luận chính, nói trước rồi demo để chứng minh |
| 3. Demo | 10 phút | Lần lượt bài 1, 2, 3 |
| 4. Chốt | 1 phút | Nhắc lại 3 điều rút ra, trả lời câu hỏi |

## Chuẩn bị trước (không tính giờ)

```bash
docker pull nginx:1.29-alpine                                              # khỏi chờ tải lúc demo
docker pull kindest/node:v1.37.0
docker compose -f 02-docker/compose.yaml build                             # tạo sẵn image nginx-demo:1.0
kind create cluster --name nginx-local --config 03-k8s/kind-config.yaml    # tạo cụm mất 30–60 giây
kind load docker-image nginx-demo:1.0 --name nginx-local
```

- Bài 1: Nginx đã cài, file cấu hình đã chép theo [01-linux](01-linux/README.md).
- Mở 2 terminal ở thư mục gốc dự án, chạy `alias k='kubectl --context kind-nginx-local'` ở cả hai.
- Mở trình duyệt với 3 tab: `127.0.0.1:8081`, `127.0.0.1:8082`, `127.0.0.1:8083`.

---

## Phần 1. Mở đầu: khái niệm (2 phút)

> Đây là lời nói: đọc tự nhiên, không cần thuộc từng chữ. Chữ in nghiêng trong [ngoặc vuông] là việc làm trên màn hình. Đổi "anh/chị" cho đúng cách bạn gọi lead.

**Giới thiệu bài**

Em xin trình bày bài thực hành về Nginx ạ.

Ý tưởng của bài khá đơn giản: em lấy **một trang web**, rồi chạy nó bằng **ba cách khác nhau**. Cách thứ nhất là cài thẳng lên Linux, cách thứ hai là đóng gói bằng Docker, và cách thứ ba là để Kubernetes quản lý. Mục đích là để thấy mỗi cách giúp mình đỡ việc hơn cách trước ở chỗ nào.

Trước khi demo, em nói nhanh mấy khái niệm sẽ dùng.

**Nginx**

Đầu tiên là Nginx. Nginx là một máy chủ web. Hiểu đơn giản là trình duyệt gửi yêu cầu tới, Nginx trả trang web về. Cả ba bài đều dùng Nginx, chỉ khác là nó chạy ở đâu và ai quản lý nó.

**Docker: image và container**

Thứ hai là Docker. Ở đây có hai từ cần nhớ là image và container.

Image giống như một cái khuôn. Bên trong đóng gói sẵn Nginx, file cấu hình và trang web. Container là cái mình chạy ra từ cái khuôn đó. Một khuôn thì làm ra bao nhiêu container cũng giống hệt nhau.

Container nhẹ hơn máy ảo nhiều, vì nó dùng chung nhân hệ điều hành với máy thật, chứ không phải cài cả một hệ điều hành riêng.

**Kubernetes**

Thứ ba là Kubernetes, hay gọi tắt là K8s. Cái này dùng để quản lý container.

Điểm hay của nó là mình không phải ra lệnh từng bước. Mình chỉ **khai báo** mình muốn gì, ví dụ "em muốn lúc nào cũng có hai bản Nginx chạy", thì K8s tự lo cho đúng như vậy.

Trong K8s có ba thứ em sẽ nhắc tới trong demo:

- **Pod** là chỗ container chạy. Ở đây mỗi Pod là một Nginx.
- **Deployment** là bản khai báo: chạy image nào, bao nhiêu Pod. Pod nào mất thì nó tạo lại.
- **Service** là một địa chỉ cố định đứng trước các Pod. Pod có thể bị thay liên tục, nhưng người dùng vẫn vào đúng một địa chỉ, và Service chia request cho các Pod.

**Sơ đồ ba bài**

*[Chỉ vào sơ đồ]*

```text
Bài 1  Trình duyệt → :8081 → Nginx cài trên Linux
Bài 2  Trình duyệt → :8082 → Container Nginx
Bài 3  Trình duyệt → :8083 → Service → Pod Nginx   (cụm kind 1 node)
```

Ba bài chạy ở ba cổng khác nhau: bài Linux ở cổng 8081, bài Docker ở 8082, bài Kubernetes ở 8083. Nên cả ba chạy song song được, không đụng nhau.

**Trang web dùng chung**

*[Mở một tab trình duyệt]*

Còn đây là trang web dùng chung cho cả ba bài. Anh/chị để ý giúp em ô **"Được phục vụ bởi"**. Ô này tự hiện tên của nơi đang trả lời: bài Linux là tên máy, bài Docker là mã của container, bài Kubernetes là tên Pod.

Lát nữa khi em xóa hay nhân bản, mình chỉ cần nhìn ô này là biết ngay chuyện gì đang xảy ra.

---

## Phần 2. Rút ra từ 3 bài (2 phút)

> *[Chiếu bảng này lên trong lúc nói]*

| | Linux trực tiếp | Docker | Kubernetes |
|---|---|---|---|
| Cài đặt, cấu hình | Làm tay trên từng máy | Gói 1 lần vào image, chạy đâu cũng giống | Dùng lại đúng image của Docker |
| Nginx sập | Nằm im, phải bật lại bằng tay | Nằm im, trừ khi cấu hình restart policy | **Tự chạy lại**, có sẵn |
| Bị xóa / mất | Cài lại | `up -d` tạo lại từ image | **Deployment tự tạo Pod mới** |
| Thêm bản sao | Không thực tế | Tự chạy thêm, mỗi bản một cổng | **Đổi một con số**, chung một địa chỉ |
| Độ phức tạp | Thấp | Trung bình | Cao nhất |

**Mở phần**

Em xin nói kết luận trước, rồi demo để chứng minh ạ. Sau ba bài, em rút ra ba điều.

**Thứ nhất: Docker giải quyết chuyện đóng gói**

Ở bài Linux, cài đặt và cấu hình đều làm bằng tay trên máy. Sang máy khác là lại phải làm lại từ đầu.

Với Docker, em gói hết vào một image. Build một lần là chạy ở đâu cũng giống nhau. Bằng chứng là bài Kubernetes dùng lại đúng image của bài Docker, không phải build lại gì cả.

**Thứ hai: Kubernetes giải quyết chuyện vận hành**

Docker đóng gói tốt, nhưng nếu container chết thì nó nằm im, trừ khi mình cấu hình thêm. Còn muốn chạy nhiều bản thì phải tự chạy thêm, mà mỗi bản lại phải một cổng riêng.

Kubernetes thì làm sẵn hết. Pod mất thì nó tự tạo lại. Container chết thì nó tự chạy lại. Muốn thêm bản sao thì chỉ đổi một con số. Và người dùng vẫn vào đúng một địa chỉ.

**Thứ ba: giới hạn của bài lab**

Cụm Kubernetes của em chỉ có một máy. Nên dù có hai Pod, máy tắt thì vẫn dừng hết. Muốn chịu được chuyện hỏng cả máy thì phải có nhiều máy.

**Kết lại**

Từ đó em thấy: web nhỏ, chạy trên một máy thì Linux hay Docker là đủ. Kubernetes đáng dùng khi cần nhiều bản sao và muốn hệ thống tự vận hành, vì đổi lại nó phức tạp hơn và tốn tài nguyên hơn.

Giờ em demo lần lượt từng cách để thấy rõ mấy điểm này ạ.

---

## Phần 3. Demo từng bài (10 phút)

| Phút | Bài | Người xem thấy |
|---|---|---|
| 0–2 | 1. Linux | Trang ở `:8081`; worker chết, master tự tạo lại |
| 2–5 | 2. Docker | Trang ở `:8082`; xóa container rồi tạo lại, ID đổi, nội dung y hệt |
| 5–10 | 3. Kubernetes | Trang ở `:8083`; xóa Pod tự tạo lại; container chết tự chạy lại; 2 Pod cùng trả lời |

Lệnh đầy đủ và giải thích chi tiết nằm trong README của từng bài.

### Bài 1: Linux (2 phút)

Nói: *"Cách đầu tiên: cài Nginx thẳng lên hệ điều hành, hệ điều hành quản lý nó như một dịch vụ."*

```bash
cat 01-linux/nginx-demo.conf                 # nghe 127.0.0.1:8081, lấy trang từ /srv/nginx-demo/html
sudo nginx -t                                # kiểm tra cú pháp TRƯỚC khi nạp
sudo systemctl reload nginx                  # nạp cấu hình, không ngắt kết nối
curl -i http://127.0.0.1:8081/               # HTTP/1.1 200 OK
curl http://127.0.0.1:8081/whoami            # tên máy
```

Mở tab `:8081`. Sau đó cho xem Nginx tự xử lý khi một worker chết:

```bash
M=$(cat /run/nginx.pid)
ps -o pid,ppid,user,cmd -p $M --ppid $M      # 1 master + các worker
sudo kill -9 <PID-một-worker>
ps -o pid,ppid,user,cmd -p $M --ppid $M      # có worker mới, PID mới
```

Nói: *"Worker chết thì master tạo lại. Nhưng nếu cả Nginx sập thì mặc định nằm im, phải bật lại bằng tay. Cài đặt và cấu hình cũng đều làm tay trên từng máy."*

### Bài 2: Docker (3 phút)

Nói: *"Cách thứ hai: gói Nginx, cấu hình và trang web vào một image. Container là một lần chạy từ image đó."*

1. Cho xem 3 dòng [Dockerfile](02-docker/Dockerfile): image nền, chép cấu hình, chép trang web.
2. Chạy và ghi lại ID container:

   ```bash
   docker compose -f 02-docker/compose.yaml up -d --build
   curl http://127.0.0.1:8082/whoami            # ví dụ 2a31510279cb
   ```

3. Xóa rồi tạo lại:

   ```bash
   docker compose -f 02-docker/compose.yaml down
   curl -s http://127.0.0.1:8082/ || echo "mất trang: container đã bị xóa"
   docker compose -f 02-docker/compose.yaml up -d
   curl http://127.0.0.1:8082/whoami            # ID KHÁC, nội dung trang y hệt
   ```

Nói: *"Mọi thứ nằm trong image nên tạo lại lúc nào cũng ra đúng trang. Nhưng Docker không tự lo vận hành: container chết thì nằm im nếu không cấu hình restart policy, muốn nhiều bản thì phải tự chạy thêm, mỗi bản một cổng."*

### Bài 3: Kubernetes (5 phút)

Nói: *"Cách thứ ba: dùng lại đúng image vừa rồi, nhưng để Kubernetes quản lý. Em chỉ khai báo muốn gì, K8s tự làm cho đúng."*

**Terminal 2** để theo dõi Pod suốt phần này:

```bash
k get pods -l app=nginx-demo -w
```

1. Cho xem [deployment.yaml](03-k8s/manifests/deployment.yaml) (chỉ chú ý `replicas: 1`, `image`, nhãn `app: nginx-demo`) và [service.yaml](03-k8s/manifests/service.yaml) (`selector` cùng nhãn đó).
2. Triển khai:

   ```bash
   k apply -f 03-k8s/manifests/
   k get pods                                   # 1/1 Running
   curl http://127.0.0.1:8083/whoami            # tên Pod
   ```

   Mở tab `:8083`.

3. **Xóa Pod, K8s tự tạo Pod mới:**

   ```bash
   k delete pod -l app=nginx-demo
   k get pods                                   # Pod mới, tên khác
   curl http://127.0.0.1:8083/whoami            # tên mới, URL vẫn dùng được
   ```

   Terminal 2 hiện `Terminating` → `ContainerCreating` → `Running`.

4. **Container chết bên trong Pod, K8s tự chạy lại:**

   ```bash
   k exec deploy/nginx-demo -- nginx -s stop
   sleep 5
   k get pods                                   # RESTARTS = 1, tên Pod giữ nguyên
   ```

   Nói: *"Ở Docker phải tự cấu hình mới có, ở K8s có sẵn."*

5. **Nhân bản và chia tải:**

   ```bash
   k scale deployment/nginx-demo --replicas=2
   k rollout status deployment/nginx-demo
   for i in $(seq 1 20); do curl -s http://127.0.0.1:8083/whoami; done | sort | uniq -c
   k scale deployment/nginx-demo --replicas=1
   ```

   Thấy 2 tên Pod, số lần mỗi Pod trả lời chênh nhau. Dùng vòng lặp `curl`, đừng bấm F5: trình duyệt giữ lại kết nối cũ nên thường chỉ ra một Pod.

Nói: *"Pod mất thì K8s tạo lại, container chết thì K8s chạy lại, cần thêm bản sao thì đổi một con số, và địa chỉ truy cập không đổi."*

---

## Phần 4. Chốt (1 phút)

Nhắc lại 3 điều ở Phần 2:

1. Docker giải quyết **đóng gói**: build một lần, chạy ở đâu cũng giống.
2. Kubernetes giải quyết **vận hành**: tự phục hồi, nhân bản, địa chỉ ổn định.
3. Bài lab chạy trên **1 máy**, chưa chịu được việc máy tắt.

### Câu hỏi lead có thể hỏi

| Câu hỏi | Trả lời ngắn |
|---|---|
| Có Docker rồi sao còn cần K8s? | Docker chạy container. K8s quản lý nhiều container: tự tạo lại, nhân bản, chia tải. Ở bài 2, scale lên 2 bị lỗi trùng cổng; ở bài 3 chỉ đổi một con số. |
| Có 2 Pod rồi, máy hỏng có sao không? | Có. Cả 2 Pod chạy trên cùng 1 máy. Cần cụm nhiều node trên nhiều máy. |
| Container khác máy ảo thế nào? | Container dùng chung kernel với máy nên nhẹ, khởi động vài giây. Máy ảo có hệ điều hành riêng, nặng hơn nhiều. |
| Sao phải `kind load docker-image`? | Cụm kind có kho image riêng, không thấy image trong Docker của máy. Image này cũng không có trên internet để tải về. |
| Sửa cấu hình Linux có tác dụng ngay không? | Không. Phải `nginx -t` rồi `reload`. |

---

## Dọn sau demo

```bash
kind delete cluster --name nginx-local
docker compose -f 02-docker/compose.yaml down
sudo rm /etc/nginx/conf.d/nginx-demo.conf
sudo nginx -t && sudo systemctl reload nginx    # đóng cổng 8081; chỉ stop nginx nếu cài riêng cho lab
kubectl config use-context kind-nrapp           # trả context kubectl về cụm bạn dùng trước đó
```

## Nếu có sự cố trong lúc demo

| Sự cố | Cách xử lý nhanh |
|---|---|
| Cụm kind chưa sẵn sàng | Tạo cụm và nạp image **trước** buổi demo, chỉ trình bày `k apply` và các bước thử |
| `curl` lỗi ở bài 3 | `k get pods`: Pod chưa Running thì chờ; `ErrImagePull` thì chạy lại `kind load docker-image` |
| Cổng bị dùng | `ss -ltnp \| grep 808` rồi dừng chương trình đang dùng cổng đó |
| Scale lên 2 mà curl chỉ ra 1 tên | Chờ `k rollout status` xong rồi chạy lại vòng lặp |
