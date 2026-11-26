# Học Kubernetes (K8s) qua bài Nginx

Mỗi lệnh được tách ra từng phần: **phần đó là gì, nghĩa là gì**. Mọi kết quả in trong file đều chạy thật trên máy này ngày 26/11/2026 (kind 0.33.0, kubectl 1.37.2, Kubernetes 1.37.0).

Nên học [LENH-LINUX.md](LENH-LINUX.md) và [LENH-DOCKER.md](LENH-DOCKER.md) trước.

Trên máy đang có hai cụm của bài lab:

| Cụm | Số node | Cổng trên máy | File cấu hình |
|---|---|---|---|
| `nginx-local` | 1 node (control-plane, vừa điều khiển vừa chạy Pod) | `127.0.0.1:8083` | `03-k8s/kind-config.yaml` |
| `nginx-multi` | 3 node (1 control-plane + 2 worker) | `127.0.0.1:8084` | `04-k8s-multinode/kind-config.yaml` |

| Phần | Học gì | Mục |
|---|---|---|
| 1 | **Node**, **Pod** là gì, lồng vào nhau thế nào | 1 – 2 |
| 2 | Node | 3 – 5 |
| 3 | Pod | 6 – 9 |
| 4 | **Truy cập Pod** thế nào | 10 – 12 |
| 5 | Triển khai: file YAML, lệnh `kind` và `kubectl` | 13 – 18 |
| 6 | So sánh 3 môi trường triển khai: Linux, Docker, K8s | 19 |
| | Tự kiểm tra | 20 |
| 7 | Kiến thức nền (đọc sau): vì sao cần K8s, tự phục hồi, lỗi hay gặp | 21 – 23 |

**Học trước** mục 1 – 20: node, Pod, truy cập Pod là các câu trong note; triển khai và so sánh là phần lead cần xem. Phần 7 đọc sau.

---

# Phần 1. Node, Pod là gì

---

## 1. Các khái niệm chính

| Từ | Nghĩa | Trong bài |
|---|---|---|
| **Cluster** (cụm) | Một nhóm máy chạy Kubernetes, quản lý chung | `nginx-local`, `nginx-multi` |
| **Node** | Một máy trong cụm (máy thật, máy ảo, hoặc ở bài này là container) | `nginx-local-control-plane` |
| **Control-plane** | Node "bộ não": nhận lệnh, lưu trạng thái, quyết định Pod chạy ở đâu | `nginx-multi-control-plane` |
| **Worker** | Node chạy Pod ứng dụng | `nginx-multi-worker`, `nginx-multi-worker2` |
| **Pod** | Đơn vị nhỏ nhất K8s chạy: bọc **một hoặc vài container**, có một IP riêng | `nginx-demo-565c6ddc5b-8r4w8` |
| **Deployment** | Khai báo "chạy N bản của Pod này". Lo việc tạo bù, cập nhật phiên bản | `deployment/nginx-demo` |
| **ReplicaSet** | Do Deployment tạo ra, trực tiếp giữ đúng N Pod | `nginx-demo-565c6ddc5b` |
| **Service** | Địa chỉ cố định đứng trước các Pod, chia request cho chúng | `service/nginx-demo` |
| **Label** (nhãn) | Cặp `khóa=giá_trị` dán lên đối tượng | `app=nginx-demo` |
| **Selector** | Điều kiện chọn theo nhãn. Service và Deployment dùng nó để biết Pod nào là "của mình" | `selector: app: nginx-demo` |
| **Namespace** | Ngăn chia cụm thành từng khu | Pod ứng dụng ở `default`; Pod hệ thống ở `kube-system` |
| **Manifest** | File YAML khai báo đối tượng | `03-k8s/manifests/*.yaml` |
| **kubectl** | Lệnh để nói chuyện với cụm | |
| **kind** | "Kubernetes in Docker": tạo cụm mà mỗi node là một container Docker. Dùng để học, thử trên một máy | |

---

## 2. Mọi thứ lồng vào nhau thế nào

```text
Cụm nginx-multi
├── Node nginx-multi-control-plane   (bộ não, không chạy Pod ứng dụng)
├── Node nginx-multi-worker
│     └── Pod nginx-demo-...-4mdlc   IP 10.244.1.3
│           └── Container nginx      (image nginx-demo:1.0)
└── Node nginx-multi-worker2
      ├── Pod nginx-demo-...-mpdv7   IP 10.244.2.3
      └── Pod nginx-demo-...-ctw89   IP 10.244.2.4

Service nginx-demo (10.96.76.81, NodePort 30083) → chia request cho các Pod có nhãn app=nginx-demo
Deployment nginx-demo → ReplicaSet → giữ đủ 2 Pod
```

---

# Phần 2. Node

---

## 3. `kubectl get nodes`

| Phần | Nghĩa |
|---|---|
| `kubectl` | Lệnh nói chuyện với cụm |
| `get` | Liệt kê đối tượng |
| `nodes` | Loại đối tượng: node |
| `-o wide` (thêm vào cuối) | In thêm cột: IP, hệ điều hành, kernel, container runtime |

Cụm `nginx-multi`:

```text
NAME                        STATUS     ROLES           AGE    VERSION
nginx-multi-control-plane   Ready      control-plane   141m   v1.37.0
nginx-multi-worker          NotReady   <none>          141m   v1.37.0
nginx-multi-worker2         Ready      <none>          141m   v1.37.0
```

| Cột | Nghĩa |
|---|---|
| `NAME` | Tên node |
| `STATUS` | `Ready`: khỏe, nhận Pod được. `NotReady`: mất liên lạc. Ở đây `nginx-multi-worker` đang bị tắt (thử ở mục 22) |
| `ROLES` | `control-plane` là bộ não. `<none>` là worker thường |
| `AGE` | Có trong cụm bao lâu |
| `VERSION` | Phiên bản Kubernetes trên node |

Thêm `-o wide` (cụm `nginx-local`, lược bớt cột):

```text
NAME                        STATUS   INTERNAL-IP   OS-IMAGE                       KERNEL-VERSION             CONTAINER-RUNTIME
nginx-local-control-plane   Ready    172.26.0.3    Debian GNU/Linux 13 (trixie)   7.0.0-34-generic (amd64)   containerd://2.3.4
```

| Cột | Nghĩa |
|---|---|
| `INTERNAL-IP` | IP của node trong mạng của cụm |
| `OS-IMAGE` | Hệ điều hành của node: Debian 13 |
| `KERNEL-VERSION` | `7.0.0-34-generic`, **giống hệt máy thật**, vì node kind là container, dùng chung kernel |
| `CONTAINER-RUNTIME` | Chương trình chạy container trên node: containerd |

---

## 4. Node trong kind là container Docker

### `docker ps --filter name=nginx-`

| Phần | Nghĩa |
|---|---|
| `docker ps` | Liệt kê container đang chạy (LENH-DOCKER mục 12) |
| `--filter name=nginx-` | Chỉ lấy container có tên chứa `nginx-` |

```text
NAMES                       IMAGE                  STATUS       PORTS
nginx-multi-control-plane   kindest/node:v1.37.0   Up 2 hours   127.0.0.1:40637->6443/tcp, 127.0.0.1:8084->30083/tcp
nginx-multi-worker2         kindest/node:v1.37.0   Up 2 hours
nginx-local-control-plane   kindest/node:v1.37.0   Up 6 hours   127.0.0.1:34689->6443/tcp, 127.0.0.1:8083->30083/tcp
nginx-demo-nginx-1          nginx-demo:1.0         Up 6 hours   127.0.0.1:8082->80/tcp
```

| Thấy gì | Nghĩa |
|---|---|
| Mỗi node là một container, image `kindest/node` | kind giả lập "nhiều máy" bằng nhiều container trên một máy thật |
| `nginx-multi-worker` không có trong danh sách | Container node này đang tắt, nên node `NotReady` (mục 3) |
| `->6443/tcp` | Cổng 6443 là API server của cụm. `kubectl` gọi vào cổng này |
| `127.0.0.1:8083->30083/tcp` | Cổng 8083 của máy chuyển vào cổng 30083 của node, tức NodePort của Service (mục 10) |
| `nginx-demo-nginx-1` | Container của bài Docker, không thuộc cụm nào |

Pod chạy **bên trong** container node. Vậy có hai tầng: container node (Docker quản lý) chứa container của Pod (containerd trong node quản lý).

---

## 5. Trên một node có những gì

Xem các chương trình đang chạy trong node: `docker exec nginx-local-control-plane ps -eo comm`

Xem các Pod hệ thống: `kubectl get pods -n kube-system -o wide`

| Phần | Nghĩa |
|---|---|
| `-n kube-system` | Xem trong namespace `kube-system`, nơi chứa Pod hệ thống của cụm. Không ghi `-n` thì là `default` |

| Thành phần | Chạy trên | Làm gì |
|---|---|---|
| `kube-apiserver` | Control-plane | Cổng vào duy nhất của cụm. `kubectl` và mọi thành phần khác đều nói chuyện qua nó |
| `etcd` | Control-plane | Cơ sở dữ liệu lưu toàn bộ trạng thái cụm |
| `kube-scheduler` | Control-plane | Chọn node cho Pod mới |
| `kube-controller-manager` | Control-plane | Liên tục so khai báo với thực tế, thiếu thì tạo, thừa thì xóa (ví dụ giữ đủ số Pod) |
| `kubelet` | Mọi node | "Quản đốc" của node: nhận việc từ API server, bảo containerd chạy container, báo cáo tình trạng |
| `containerd` | Mọi node | Chạy container thật sự |
| `kube-proxy` | Mọi node | Dựng luật chuyển tiếp để Service gửi được request tới Pod |
| `coredns` | Pod trong cụm | Phân giải tên Service thành IP (mục 11) |
| `kindnet` | Pod trong cụm | Mạng giữa các Pod (riêng của kind) |

Control-plane và worker khác nhau:

| | Control-plane | Worker |
|---|---|---|
| Có các thành phần bộ não | Có | Không |
| Chạy Pod ứng dụng | Không. `kubectl describe node nginx-multi-control-plane` có dòng `Taints: node-role.kubernetes.io/control-plane:NoSchedule`, nghĩa là "không xếp Pod lên đây" | Có |
| Ngoại lệ | Cụm `nginx-local` chỉ có 1 node nên kind bỏ dòng cấm này, Pod chạy luôn trên control-plane | |

---

# Phần 3. Pod

---

## 6. Pod khác container thế nào

| | Container | Pod |
|---|---|---|
| Là gì | Một tiến trình được tách riêng (LENH-DOCKER mục 8) | Cái vỏ bọc một hoặc vài container |
| IP | | **Một IP cho cả Pod**. Các container trong cùng Pod gọi nhau qua `localhost` |
| K8s quản lý trực tiếp | Không | Có. K8s tạo, xóa, chuyển **Pod**, không làm việc lẻ với container |
| Bài này | Container `nginx` | Mỗi Pod chỉ có 1 container `nginx` |

Pod là **đồ dùng một lần**: chết hoặc bị xóa thì không sửa lại mà tạo Pod mới, với tên mới và IP mới. Vì vậy không ai gọi thẳng vào Pod (mục 10).

---

## 7. `kubectl get pods -o wide`

| Phần | Nghĩa |
|---|---|
| `get pods` | Liệt kê Pod (trong namespace `default`) |
| `-o wide` | Thêm cột IP và node |
| `-l app=nginx-demo` (thêm nếu cần) | Chỉ lấy Pod có nhãn này |
| `-w` (thêm nếu cần) | Đứng chờ, Pod đổi trạng thái là in thêm dòng. Thoát bằng `Ctrl+C` |

Cụm `nginx-multi` (lược bớt 2 cột cuối):

```text
NAME                          READY   STATUS        RESTARTS   AGE    IP           NODE
nginx-demo-68b554c7c6-4mdlc   1/1     Terminating   0          137m   10.244.1.3   nginx-multi-worker
nginx-demo-68b554c7c6-ctw89   1/1     Running       0          135m   10.244.2.4   nginx-multi-worker2
nginx-demo-68b554c7c6-mpdv7   1/1     Running       0          137m   10.244.2.3   nginx-multi-worker2
```

| Cột | Nghĩa |
|---|---|
| `NAME` | Tên Pod (tách ở dưới) |
| `READY` = `1/1` | Số container đã sẵn sàng / tổng số container trong Pod |
| `STATUS` | `Running` đang chạy. `Pending` chờ xếp node. `ContainerCreating` đang tạo. `Terminating` đang bị xóa. `CrashLoopBackOff` container chết liên tục |
| `RESTARTS` | Container trong Pod đã bị chạy lại mấy lần |
| `IP` | IP của Pod. `10.244.x.x` là dải IP dành cho Pod |
| `NODE` | Pod đang nằm trên node nào |

Tên Pod `nginx-demo-68b554c7c6-ctw89`:

| Phần | Nghĩa |
|---|---|
| `nginx-demo` | Tên Deployment |
| `68b554c7c6` | Mã của ReplicaSet, tính từ nội dung khuôn Pod. Đổi khuôn thì ra mã mới |
| `ctw89` | 5 ký tự ngẫu nhiên cho từng Pod |

---

## 8. `kubectl describe pod nginx-demo-565c6ddc5b-8r4w8`

| Phần | Nghĩa |
|---|---|
| `describe` | In **mọi chi tiết** của một đối tượng, cuối cùng là phần `Events` (chuyện gì đã xảy ra) |
| `pod <tên>` | Đối tượng cần xem |

Các dòng quan trọng (cụm `nginx-local`):

```text
Name:             nginx-demo-565c6ddc5b-8r4w8
Namespace:        default
Node:             nginx-local-control-plane/172.26.0.3
Labels:           app=nginx-demo
Status:           Running
IP:               10.244.0.14
Controlled By:    ReplicaSet/nginx-demo-565c6ddc5b
    Image:          nginx-demo:1.0
    Port:           80/TCP
    Ready:          True
    Restart Count:  0
```

| Dòng | Nghĩa |
|---|---|
| `Node` | Nằm trên node nào, IP của node |
| `Labels` | Nhãn. Service tìm Pod nhờ nhãn này |
| `Controlled By` | Ai quản lý Pod này: ReplicaSet. Xóa Pod thì ReplicaSet tạo cái mới |
| `Image` | Container chạy từ image nào |
| `Restart Count` | Số lần container bị chạy lại |

Pod lỗi thì **luôn xem phần `Events` ở cuối** trước tiên: lỗi tải image, lỗi xếp node… đều ghi ở đó.

---

## 9. Xem log và vào trong Pod

### `kubectl logs nginx-demo-565c6ddc5b-8r4w8 --tail 2`

| Phần | Nghĩa |
|---|---|
| `logs` | Xem những gì container trong Pod in ra (giống `docker logs`) |
| `<tên Pod>` | Pod nào. Viết `deploy/nginx-demo` thì kubectl tự chọn một Pod của Deployment |
| `--tail 2` | 2 dòng cuối. Thêm `-f` để đứng chờ |

```text
10.244.0.1 - - [26/Nov/2026:09:06:23 +0000] "GET /whoami HTTP/1.1" 200 28 "-" "curl/8.14.1" "-"
127.0.0.1 - - [26/Nov/2026:09:06:37 +0000] "GET / HTTP/1.1" 200 989 "-" "curl/8.5.0" "-"
```

| Phần | Nghĩa |
|---|---|
| `10.244.0.1` | Request gửi từ node (thử ở mục 10, cách 6) |
| `127.0.0.1` | Request đi qua `port-forward` (mục 10, cách 2): nó vào Pod từ chính bên trong Pod |
| `28` | `nginx-demo-565c6ddc5b-8r4w8` (27 ký tự) + xuống dòng |

### `kubectl exec nginx-demo-565c6ddc5b-8r4w8 -- hostname`

| Phần | Nghĩa |
|---|---|
| `exec` | Chạy lệnh bên trong container của Pod (giống `docker exec`) |
| `<tên Pod>` | Pod nào. Cũng viết được `deploy/nginx-demo` |
| `--` | Dấu ngăn: phía sau là lệnh chạy **trong Pod**, không phải tùy chọn của kubectl |
| `hostname` | Lệnh chạy. Kết quả: `nginx-demo-565c6ddc5b-8r4w8`, tên máy trong Pod chính là tên Pod |

Vào hẳn shell: `kubectl exec -it deploy/nginx-demo -- sh`, gõ `exit` để ra.

---

# Phần 4. Truy cập Pod thế nào

---

## 10. Sáu cách, thử thật trên cụm `nginx-local`

Pod lúc thử: `nginx-demo-565c6ddc5b-8r4w8`, IP `10.244.0.14`. Mỗi cách đều gọi `/whoami`, Pod trả về tên của nó.

### Cách 1: qua cổng trên máy (NodePort): `curl http://127.0.0.1:8083/whoami`

Kết quả: `nginx-demo-565c6ddc5b-8r4w8`. Đây là cách bài lab dùng.

Đường đi của request:

```text
curl 127.0.0.1:8083 (máy thật)
  → Docker chuyển vào container node nginx-local-control-plane, cổng 30083   (extraPortMappings, mục 13)
  → NodePort 30083 của Service nginx-demo                                    (kube-proxy, mục 15)
  → một Pod có nhãn app=nginx-demo, cổng 80
  → Nginx trả về tên Pod
```

### Cách 2: `kubectl port-forward pod/nginx-demo-565c6ddc5b-8r4w8 8090:80`

| Phần | Nghĩa |
|---|---|
| `port-forward` | Mở một "đường hầm" từ máy vào Pod, đi qua API server |
| `pod/<tên>` | Tới Pod nào |
| `8090:80` | Cổng 8090 trên máy → cổng 80 trong Pod |

```text
Forwarding from 127.0.0.1:8090 -> 80
Forwarding from [::1]:8090 -> 80
Handling connection for 8090
```

| Dòng | Nghĩa |
|---|---|
| `Forwarding from 127.0.0.1:8090 -> 80` | Đường hầm đã mở, gọi `http://127.0.0.1:8090` được |
| `[::1]:8090` | Như trên, cho IPv6 |
| `Handling connection for 8090` | Có một request vừa đi qua |

Lệnh đứng đó tới khi `Ctrl+C`. Dùng để **gỡ lỗi**, không dùng cho người dùng thật.

### Cách 3: `kubectl port-forward svc/nginx-demo 8091:80`

Giống cách 2 nhưng ghi Service, không cần biết tên Pod. Lưu ý: kubectl tự chọn **một** Pod phía sau Service rồi nối thẳng vào Pod đó, **không** chia đều request. Pod đó chết thì đường hầm đứt, phải chạy lại lệnh.

### Cách 4: vào trong Pod: `kubectl exec nginx-demo-565c6ddc5b-8r4w8 -- hostname`

Kết quả: `nginx-demo-565c6ddc5b-8r4w8`. Không phải gọi qua mạng mà chạy lệnh ngay trong Pod (mục 9).

### Cách 5: từ Pod khác, gọi bằng tên Service

`kubectl exec nginx-demo-565c6ddc5b-8r4w8 -- curl -s http://nginx-demo/whoami`

| Phần | Nghĩa |
|---|---|
| `curl -s http://nginx-demo/whoami` | Chạy trong Pod: gọi Service bằng **tên** `nginx-demo` |

Kết quả: `nginx-demo-565c6ddc5b-8r4w8`. Tên đầy đủ `nginx-demo.default.svc.cluster.local` (`<service>.<namespace>.svc.cluster.local`) cũng cho cùng kết quả. coredns đổi tên này thành IP của Service. Đây là cách **các ứng dụng trong cụm gọi nhau**.

### Cách 6: gọi thẳng IP của Pod hoặc IP của Service

| Gọi từ | Lệnh | Kết quả |
|---|---|---|
| Máy thật | `curl -s --max-time 3 http://10.244.0.14/whoami` | Không tới được: hết 3 giây, curl thoát mã `28` (hết giờ) |
| Bên trong node | `docker exec nginx-local-control-plane curl -s http://10.244.0.14/whoami` | `nginx-demo-565c6ddc5b-8r4w8` |
| Bên trong node, IP Service | `docker exec nginx-local-control-plane curl -s http://10.96.164.125/whoami` | `nginx-demo-565c6ddc5b-8r4w8` |

| Phần | Nghĩa |
|---|---|
| `--max-time 3` | Chờ tối đa 3 giây |
| `docker exec nginx-local-control-plane curl …` | Chạy `curl` bên trong container node, tức đứng "trong cụm" |

IP Pod và IP Service **chỉ dùng được trong cụm**. Riêng IP Pod còn **đổi** mỗi khi Pod được tạo lại, nên không bao giờ dùng IP Pod làm địa chỉ cố định.

---

## 11. Tóm tắt: dùng cách nào khi nào

| Cách | Gọi từ đâu | Dùng khi | Địa chỉ có đổi không |
|---|---|---|---|
| 1. NodePort qua cổng máy | Ngoài cụm | Người dùng, demo | Không |
| 2. `port-forward pod/…` | Máy chạy kubectl | Gỡ lỗi đúng một Pod | Pod chết là mất |
| 3. `port-forward svc/…` | Máy chạy kubectl | Gỡ lỗi nhanh, không cần biết tên Pod | Không |
| 4. `kubectl exec` | Bên trong Pod | Xem file, chạy lệnh trong Pod | |
| 5. Tên Service (`http://nginx-demo`) | Pod khác trong cụm | Các ứng dụng gọi nhau | Không |
| 6. IP Pod | Trong cụm | Gần như không bao giờ | **Đổi** khi Pod tạo lại |

Trên cloud còn có Service kiểu `LoadBalancer` (cấp IP công cộng) và Ingress (dùng tên miền). Bài này chưa dùng.

---

## 12. Service đang gửi request tới Pod nào

### `kubectl get endpointslices -l kubernetes.io/service-name=nginx-demo`

| Phần | Nghĩa |
|---|---|
| `endpointslices` | Danh sách địa chỉ thật (IP Pod) phía sau một Service |
| `-l kubernetes.io/service-name=nginx-demo` | Chỉ lấy của Service `nginx-demo` |

```text
NAME               ADDRESSTYPE   PORTS   ENDPOINTS     AGE
nginx-demo-7v5pk   IPv4          80      10.244.0.14   5h42m
```

| Cột | Nghĩa |
|---|---|
| `ENDPOINTS` | IP các Pod đang nhận request. Ở đây đúng IP của Pod duy nhất |
| `PORTS` | Cổng trên Pod |

Trống thì nghĩa là Service không tìm được Pod nào: kiểm tra `selector` của Service có khớp nhãn Pod không, và Pod đã `Running` chưa.

---

# Phần 5. Triển khai

---

## 13. `03-k8s/kind-config.yaml`: từng dòng

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30083
        hostPort: 8083
        listenAddress: "127.0.0.1"
```

| Dòng | Nghĩa |
|---|---|
| `kind: Cluster` | File này khai báo một cụm |
| `apiVersion: kind.x-k8s.io/v1alpha4` | Phiên bản định dạng file của kind |
| `nodes:` | Danh sách node |
| `- role: control-plane` | Một node control-plane. Bài 3 chỉ có node này |
| `extraPortMappings:` | Mở cổng từ máy thật vào container node (giống `-p` của Docker) |
| `containerPort: 30083` | Cổng trong node: trùng `nodePort` của Service |
| `hostPort: 8083` | Cổng trên máy thật |
| `listenAddress: "127.0.0.1"` | Chỉ nhận từ chính máy này |

Bài 4 (`04-k8s-multinode/kind-config.yaml`) giống vậy, đổi `hostPort: 8084` và thêm hai dòng `- role: worker`.

---

## 14. `03-k8s/manifests/deployment.yaml`: từng dòng

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-demo
  template:
    metadata:
      labels:
        app: nginx-demo
    spec:
      containers:
        - name: nginx
          image: nginx-demo:1.0
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 80
```

| Dòng | Nghĩa |
|---|---|
| `apiVersion: apps/v1` | Nhóm API chứa Deployment |
| `kind: Deployment` | Loại đối tượng |
| `metadata: name: nginx-demo` | Tên Deployment |
| `spec:` | Phần khai báo **mong muốn** |
| `replicas: 1` | Muốn luôn có 1 Pod |
| `selector: matchLabels: app: nginx-demo` | Pod nào có nhãn `app=nginx-demo` là của Deployment này |
| `template:` | **Khuôn** để đúc Pod |
| `metadata: labels: app: nginx-demo` | Dán nhãn này lên mỗi Pod. Phải khớp `selector` ở trên |
| `containers:` | Danh sách container trong Pod |
| `- name: nginx` | Tên container |
| `image: nginx-demo:1.0` | Image dùng để chạy |
| `imagePullPolicy: IfNotPresent` | Node đã có image thì dùng luôn, không tải từ mạng. Image này chỉ có trên máy, không có trên Docker Hub |
| `ports: - containerPort: 80` | Container nghe cổng 80. Dòng này để ghi chú; Nginx trong image vẫn nghe 80 dù có ghi hay không |

---

## 15. `03-k8s/manifests/service.yaml`: từng dòng

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-demo
spec:
  type: NodePort
  selector:
    app: nginx-demo
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30083
```

| Dòng | Nghĩa |
|---|---|
| `kind: Service` | Loại đối tượng |
| `metadata: name: nginx-demo` | Tên Service. Cũng là **tên DNS** để gọi trong cụm: `http://nginx-demo` |
| `type: NodePort` | Ngoài IP trong cụm, mở thêm một cổng trên **mọi node** (dải 30000–32767) |
| `selector: app: nginx-demo` | Gửi request tới các Pod có nhãn này |
| `port: 80` | Cổng của Service (gọi `http://nginx-demo:80`) |
| `targetPort: 80` | Cổng của Pod nhận request |
| `nodePort: 30083` | Cổng mở trên node. Khớp `containerPort: 30083` trong kind-config |

### `kubectl get svc nginx-demo`

| Phần | Nghĩa |
|---|---|
| `svc` | Viết tắt của `service` |

```text
NAME         TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
nginx-demo   NodePort   10.96.164.125   <none>        80:30083/TCP   5h43m
```

| Cột | Nghĩa |
|---|---|
| `TYPE` | Loại Service |
| `CLUSTER-IP` | IP cố định của Service, chỉ dùng trong cụm. `10.96.x.x` là dải dành cho Service |
| `EXTERNAL-IP` | IP ra Internet. Chỉ có khi chạy trên cloud |
| `PORT(S)` = `80:30083/TCP` | Cổng Service `80` : cổng trên node `30083` |

---

## 16. Lệnh `kind`

| Lệnh | Từng phần |
|---|---|
| `kind create cluster --name nginx-local --config 03-k8s/kind-config.yaml` | `create cluster`: tạo cụm. `--name`: tên cụm. `--config`: file cấu hình (mục 13). Thiếu `--config` thì không có cổng 8083 |
| `kind load docker-image nginx-demo:1.0 --name nginx-local` | `load docker-image`: chép image từ Docker của máy vào **bên trong các node** của cụm. Cần vì node có kho image riêng, không thấy image của Docker máy |
| `kind get clusters` | Liệt kê cụm. Máy này: `nginx-local`, `nginx-multi`, `nrapp` |
| `kind delete cluster --name nginx-local` | Xóa cụm (xóa các container node) |

---

## 17. `kubectl` nói chuyện với cụm nào

Máy có nhiều cụm, nên phải biết `kubectl` đang trỏ vào cụm nào.

| Lệnh | Từng phần | Kết quả trên máy |
|---|---|---|
| `kubectl config current-context` | `config`: cấu hình của kubectl. `current-context`: cụm đang dùng | `kind-nginx-local` |
| `kubectl config get-contexts` | Liệt kê mọi cụm kubectl biết | `kind-nginx-local`, `kind-nrapp` |
| `kubectl --context kind-nginx-local get pods` | `--context`: chỉ định cụm cho riêng lệnh này | |
| `alias k='kubectl --context kind-nginx-local'` | `alias`: đặt tên tắt. Sau đó gõ `k get pods` | |

Tên context của kind là `kind-<tên cụm>`. Thông tin này lưu trong `~/.kube/config`.

---

## 18. Các lệnh `kubectl` dùng hằng ngày

| Lệnh | Từng phần |
|---|---|
| `kubectl apply -f 03-k8s/manifests/` | `apply`: đưa khai báo vào cụm (chưa có thì tạo, có rồi thì cập nhật). `-f`: từ file, hoặc mọi file trong thư mục |
| `kubectl rollout status deployment/nginx-demo` | `rollout status`: đứng chờ tới khi Deployment triển khai xong |
| `kubectl get deploy,rs,pods` | Xem nhiều loại cùng lúc, cách nhau dấu phẩy |
| `kubectl scale deployment/nginx-demo --replicas=2` | `scale`: đổi số Pod. Chỉ đổi trong cụm; lần `apply` sau sẽ quay về số trong file |
| `kubectl delete pod -l app=nginx-demo` | `delete`: xóa. `-l`: chọn theo nhãn |
| `kubectl delete -f 03-k8s/manifests/` | Xóa mọi thứ đã tạo từ các file đó |

### `kubectl get deploy,rs,pods` (cụm `nginx-local`)

```text
NAME                         READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nginx-demo   1/1     1            1           5h43m

NAME                                    DESIRED   CURRENT   READY   AGE
replicaset.apps/nginx-demo-565c6ddc5b   1         1         1       5h43m

NAME                              READY   STATUS    RESTARTS   AGE
pod/nginx-demo-565c6ddc5b-8r4w8   1/1     Running   0          4h37m
```

| Phần | Nghĩa |
|---|---|
| Deployment `READY 1/1` | Sẵn sàng 1 / muốn 1 |
| `UP-TO-DATE` | Số Pod đã theo đúng khuôn mới nhất |
| `AVAILABLE` | Số Pod đang phục vụ được |
| ReplicaSet `DESIRED` / `CURRENT` / `READY` | Muốn / đang có / sẵn sàng |
| Deployment `AGE` 5h43m, Pod `AGE` 4h37m | Pod trẻ hơn Deployment: Pod cũ đã bị xóa khi thử, ReplicaSet tạo Pod này để bù |

---

# Phần 6. So sánh 3 môi trường triển khai

---

## 19. So sánh Linux, Docker, Kubernetes

| Tình huống | Linux (systemd) | Docker | Kubernetes |
|---|---|---|---|
| Ai trông chương trình | systemd | Docker | kubelet trên từng node, control-plane trông cả cụm |
| Cách ra lệnh | `systemctl start` | `docker run` / `compose up` | Khai báo YAML, `kubectl apply` |
| Nginx chết | Mặc định nằm im | Mặc định nằm im | Tự chạy lại container (có sẵn) |
| Bị xóa | | Không ai tạo lại | Tạo Pod mới |
| Thêm bản sao | Không | Tự chạy thêm, mỗi bản một cổng | `kubectl scale`, chung địa chỉ qua Service |
| Máy chết | Dừng hết | Dừng hết | Chuyển Pod sang node khác (cần nhiều node) |
| Địa chỉ truy cập | `127.0.0.1:8081` | `127.0.0.1:8082` | `127.0.0.1:8083` / `8084`, qua Service |
| Phải học thêm | | Image, container, compose | Node, Pod, Deployment, Service, YAML, mạng trong cụm |

---

## 20. Tự kiểm tra

| Câu hỏi | Trả lời ngắn | Mục |
|---|---|---|
| Node là gì? | Một máy trong cụm. Control-plane là bộ não; worker chạy Pod. Trong kind, mỗi node là một container Docker | 1, 4, 5 |
| Trên mỗi node luôn có gì? | `kubelet`, `containerd`, `kube-proxy` | 5 |
| Pod là gì, khác container thế nào? | Vỏ bọc một hoặc vài container, có một IP. K8s quản lý Pod, không quản lý container lẻ | 6 |
| Đọc tên Pod `nginx-demo-68b554c7c6-ctw89` thế nào? | Deployment - mã ReplicaSet - 5 ký tự ngẫu nhiên | 7 |
| Deployment, ReplicaSet, Pod liên quan thế nào? | Deployment tạo ReplicaSet, ReplicaSet giữ đủ số Pod | 1, 18 |
| Service tìm Pod bằng cách nào? | Theo nhãn: `selector app=nginx-demo` khớp nhãn trên Pod | 15, 12 |
| Truy cập Pod thế nào? | Người dùng: qua Service (NodePort `127.0.0.1:8083`). Gỡ lỗi: `port-forward`, `exec`. Trong cụm: tên Service `http://nginx-demo` | 10, 11 |
| Sao không gọi thẳng IP Pod? | Chỉ dùng được trong cụm, và đổi mỗi khi Pod tạo lại | 10 |
| Vì sao phải `kind load docker-image`? | Node có kho image riêng, không thấy image của Docker máy | 16 |
| Container chết, Pod bị xóa, node chết: K8s làm gì? | Chạy lại container / tạo Pod mới / chuyển Pod sang node khác | 22 |

---

# Phần 7. Kiến thức nền (đọc sau)

Vì sao cần K8s, tự phục hồi khi có sự cố, lỗi hay gặp.

---

## 21. Docker còn thiếu gì, K8s làm gì

| Docker một mình (LENH-DOCKER mục 15) | Kubernetes |
|---|---|
| Container bị xóa thì không ai tạo lại | Luôn giữ đúng số Pod đã khai báo. Thiếu là tạo bù |
| Muốn 2 bản thì mỗi bản một cổng, không có địa chỉ chung | Một **Service** làm địa chỉ chung, tự chia request cho các Pod |
| Mọi thứ nằm trên một máy | Một cụm gồm nhiều máy (node). Máy chết thì Pod được chuyển sang máy khác |
| Ra lệnh từng bước: build, run, stop | **Khai báo** trạng thái mong muốn trong file YAML. K8s tự làm cho thực tế khớp với khai báo |

---

## 22. Ba mức sự cố

| Sự cố | Ai xử lý | Kết quả |
|---|---|---|
| Container trong Pod chết | `kubelet` trên node chạy lại container | **Cùng Pod**, cùng tên, `RESTARTS` tăng. Chết liên tục thì `CrashLoopBackOff` |
| Pod bị xóa | ReplicaSet (do Deployment tạo) tạo Pod mới | Pod mới, tên mới, IP mới |
| Cả node chết | Control-plane đánh dấu node hỏng, xóa Pod trên đó, ReplicaSet tạo bù ở node còn sống | Pod mới trên node khác |

Thử thật mức thứ ba trên cụm `nginx-multi`: container node `nginx-multi-worker` đã bị tắt.

| Lệnh | Thấy gì | Nghĩa |
|---|---|---|
| `docker ps -a --filter name=nginx-multi-worker` | `nginx-multi-worker  Exited (130) 2 hours ago` | "Máy" worker đã tắt |
| `kubectl get nodes` | `nginx-multi-worker  NotReady` | Control-plane mất liên lạc với node |
| `kubectl describe node nginx-multi-worker` | `Ready  Unknown … Kubelet stopped posting node status.` | kubelet trên node không còn báo cáo |
| (như trên) | `Taints: node.kubernetes.io/unreachable:NoExecute` | Node bị dán nhãn "không liên lạc được": đuổi Pod đi, không xếp Pod mới vào |
| `kubectl get pods -o wide` | Pod `4mdlc` trên `nginx-multi-worker` là `Terminating`; Pod `ctw89` mới chạy trên `nginx-multi-worker2` | Pod trên node chết bị xóa, ReplicaSet tạo Pod bù ở node còn sống. Trang vẫn chạy |

Hai điều cần hiểu:

| Điều | Giải thích |
|---|---|
| Pod cũ đứng mãi ở `Terminating` | Muốn xóa hẳn thì kubelet trên node phải xác nhận, mà node đã tắt. Bật node lại (`docker start nginx-multi-worker`) là nó biến mất |
| Pod không được chuyển ngay | Node bị đánh dấu hỏng rồi, K8s còn chờ thêm mặc định 5 phút mới chuyển Pod. Deployment trong cụm này đã được sửa thêm `tolerationSeconds: 30` cho hai nhãn `not-ready` và `unreachable` để chỉ chờ 30 giây. Sửa khuôn Pod nên có ReplicaSet mới `68b554c7c6` |

---

## 23. Lỗi hay gặp

| Hiện tượng | Nguyên nhân | Cách xử lý |
|---|---|---|
| Pod `ErrImagePull` / `ImagePullBackOff` | Node không có image, đi tải từ mạng thì không thấy | `kind load docker-image nginx-demo:1.0 --name <cụm>` |
| Pod `Pending` mãi | Không node nào nhận được | `kubectl describe pod <tên>`, đọc phần `Events` |
| Pod `CrashLoopBackOff` | Container khởi động rồi chết liên tục | `kubectl logs <tên> --previous` xem log lần chết trước |
| `curl 127.0.0.1:8083` bị từ chối | Cụm tạo thiếu `--config`, hoặc không có Pod `Running` | Kiểm tra `docker ps` có `8083->30083`; `kubectl get pods` |
| `ENDPOINTS` của Service trống | `selector` không khớp nhãn Pod | So `kubectl get pods --show-labels` với `selector` trong `service.yaml` |
| `context was not found` khi dùng `--context kind-nginx-multi` | kubeconfig không còn context của cụm này | `kind export kubeconfig --name nginx-multi` thêm lại. Lệnh này **đổi luôn** cụm hiện tại sang `nginx-multi` |
