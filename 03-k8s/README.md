# Bài 3: Nginx trong Kubernetes (kind một node)

Kết quả: mở được <http://127.0.0.1:8083>; xóa Pod thì Pod mới tự được tạo; tăng lên 2 Pod thì request được chia ra.

Cần image `nginx-demo:1.0` từ bài 2 (nếu chưa có: `docker compose -f 02-docker/compose.yaml build`).

## Chạy

```bash
# 0. Ghi lại context kubectl hiện tại để khôi phục lúc dọn dẹp
kubectl config current-context

# 1. Tạo cụm một node. Cổng 8083 trên máy được nối vào NodePort 30083 của cụm
kind create cluster --name nginx-local --config 03-k8s/kind-config.yaml

# Từ đây dùng alias để luôn nói chuyện với đúng cụm này
alias k='kubectl --context kind-nginx-local'
k get nodes                                   # kỳ vọng: 1 node, STATUS Ready

# 2. Nạp image vào cụm (cụm kind có kho image riêng, không tự thấy image của Docker)
kind load docker-image nginx-demo:1.0 --name nginx-local

# 3. Triển khai
k apply -f 03-k8s/manifests/
k rollout status deployment/nginx-demo
k get pods,svc

# 4. Kiểm tra
curl -i http://127.0.0.1:8083/                # kỳ vọng: HTTP/1.1 200 OK
curl http://127.0.0.1:8083/whoami             # in ra tên Pod
```

Mở trình duyệt: <http://127.0.0.1:8083>.

## Thử vận hành

**1. Xóa Pod, K8s tự tạo lại**

```bash
k get pods
k delete pod -l app=nginx-demo
k get pods                                    # Pod mới, tên khác, đã Running
curl http://127.0.0.1:8083/whoami             # tên Pod mới, URL vẫn dùng được
```

**2. Tăng lên 2 bản sao**

```bash
k scale deployment/nginx-demo --replicas=2
k rollout status deployment/nginx-demo
k get pods
for i in $(seq 1 20); do curl -s http://127.0.0.1:8083/whoami; done | sort | uniq -c
k scale deployment/nginx-demo --replicas=1    # trả về 1 sau khi thử
```

Kỳ vọng: thấy 2 tên Pod khác nhau, số lần mỗi Pod trả lời chênh nhau (chia ngẫu nhiên, không phải đều tuyệt đối).

> Hai Pod vẫn chạy trên **cùng một máy**. Nếu máy tắt thì cả hai cùng dừng. Đây là bài học về cách K8s quản lý Pod, chưa phải chịu lỗi cấp máy chủ.

## Bổ sung: thêm thử nghiệm tự phục hồi và nhân bản

Các lệnh dùng alias `k` ở phần "Chạy". Mở terminal mới thì khai báo lại:

```bash
alias k='kubectl --context kind-nginx-local'
```

### 0. Theo dõi Pod trực tiếp (nên mở ở terminal thứ 2)

```bash
kubectl --context kind-nginx-local get pods -l app=nginx-demo -w
```

`-w` (watch) in thêm một dòng mỗi khi Pod đổi trạng thái: `Terminating` (đang xóa), `Pending` → `ContainerCreating` (đang tạo), `Running`. Để terminal này chạy trong lúc làm các bước dưới để thấy K8s phản ứng ngay. Thoát bằng Ctrl+C.

### 1. Container chết bên trong Pod: Pod giữ nguyên tên

```bash
k get pods                                    # RESTARTS = 0
k exec deploy/nginx-demo -- nginx -s stop     # tắt Nginx trong container: giả lập ứng dụng sập
sleep 5
k get pods                                    # RESTARTS = 1, TÊN POD KHÔNG ĐỔI
curl http://127.0.0.1:8083/whoami             # vẫn tên Pod cũ
```

Kỳ vọng:

```text
NAME                          READY   STATUS    RESTARTS     AGE
nginx-demo-565c6ddc5b-ntssr   1/1     Running   1 (5s ago)   30m
```

Kubernetes có hai mức tự phục hồi khác nhau:

| Sự cố | Ai xử lý | Kết quả |
|---|---|---|
| Container trong Pod chết | kubelet (chạy trên node) chạy lại container | Cùng Pod, cùng tên, `RESTARTS` tăng |
| Pod bị xóa | Deployment (qua ReplicaSet) tạo Pod mới | Pod mới, tên mới, IP mới |

Mức thứ nhất giống restart policy của Docker ở bài 2, nhưng Kubernetes **bật sẵn**: Pod của Deployment luôn có `restartPolicy: Always`. Nếu container chết liên tục, K8s chờ lâu dần giữa các lần chạy lại và Pod hiện trạng thái `CrashLoopBackOff`.

### 2. Xóa nhiều Pod cùng lúc

```bash
k scale deployment/nginx-demo --replicas=3
k rollout status deployment/nginx-demo
k get pods -o wide                            # 3 Pod, mỗi Pod một IP
k delete pod -l app=nginx-demo                # xóa cả 3
k get pods -o wide                            # 3 Pod mới: tên mới, IP mới
```

Deployment thấy "khai báo 3, thực tế 0" nên tạo lại đủ 3 Pod.

### 3. Xem chuỗi Deployment → ReplicaSet → Pod

```bash
k get deploy,rs,pods
```

Kỳ vọng (khi đang có 3 Pod):

```text
NAME                         READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nginx-demo   3/3     3            3           30m

NAME                                    DESIRED   CURRENT   READY   AGE
replicaset.apps/nginx-demo-565c6ddc5b   3         3         3       30m

NAME                              READY   STATUS    RESTARTS   AGE
pod/nginx-demo-565c6ddc5b-2mdkh   1/1     Running   0          20s
pod/nginx-demo-565c6ddc5b-jnt85   1/1     Running   0          20s
pod/nginx-demo-565c6ddc5b-z85cg   1/1     Running   0          20s
```

- Deployment tạo ReplicaSet; ReplicaSet tạo và giữ đúng số Pod. Vì vậy tên Pod bắt đầu bằng tên ReplicaSet.
- `DESIRED` là số mong muốn, `CURRENT` là số đang có, `READY` là số đã sẵn sàng phục vụ.

Xem lịch sử thay đổi số bản sao trong phần `Events` ở cuối kết quả lệnh:

```bash
k describe deployment nginx-demo
```

```text
Normal  ScalingReplicaSet  2m  deployment-controller  Scaled up replica set nginx-demo-565c6ddc5b from 1 to 3
```

### 4. Service đang chia request cho những Pod nào

```bash
k get pods -o wide                                                  # cột IP của từng Pod
k get endpointslices -l kubernetes.io/service-name=nginx-demo       # danh sách IP Service đang gửi request tới
```

Kỳ vọng (khi có 3 Pod), cột `ENDPOINTS` khớp với IP của 3 Pod:

```text
NAME               ADDRESSTYPE   PORTS   ENDPOINTS                            AGE
nginx-demo-7v5pk   IPv4          80      10.244.0.9,10.244.0.10,10.244.0.11   30m
```

Xóa một Pod rồi chạy lại lệnh: IP của Pod cũ biến mất, IP của Pod mới được thêm vào. Service tự cập nhật danh sách này nên địa chỉ `127.0.0.1:8083` không bao giờ phải đổi. Lệnh cũ `k get endpoints` vẫn chạy nhưng sẽ báo cảnh báo đã lỗi thời.

### 5. Scale về 0: không còn ai phục vụ

```bash
k scale deployment/nginx-demo --replicas=0
k get pods                                    # No resources found
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8083/    # 000: Service còn nhưng không có Pod nào
k scale deployment/nginx-demo --replicas=1    # bật lại
```

Scale về 0 chỉ dừng các Pod; cụm vẫn chạy và vẫn tốn tài nguyên. Muốn giải phóng hẳn thì xóa cụm (phần Dọn dẹp).

### 6. Lệnh `scale` và file YAML: file thắng

```bash
k scale deployment/nginx-demo --replicas=3
k get deploy nginx-demo                       # READY 3/3
k apply -f 03-k8s/manifests/                  # file vẫn ghi replicas: 1
k rollout status deployment/nginx-demo
k get deploy nginx-demo                       # READY 1/1: quay về theo file
```

`k scale` chỉ đổi trong cụm, không sửa file. Lần `apply` sau, K8s làm theo file. Muốn giữ 3 bản lâu dài thì sửa `replicas: 3` trong [deployment.yaml](manifests/deployment.yaml) rồi chạy `k apply -f 03-k8s/manifests/`.

### 7. So sánh tự phục hồi và nhân bản ở 3 bài

| Tình huống | Bài 1: Linux | Bài 2: Docker | Bài 3: Kubernetes |
|---|---|---|---|
| Worker Nginx chết | Master tạo worker mới | Như bài 1 (bên trong container) | Như bài 1 (bên trong container) |
| Cả Nginx chết | Mặc định nằm im; cần bật `Restart=on-failure` | Mặc định nằm im; cần bật restart policy | Tự chạy lại container (bật sẵn) |
| Container/Pod bị xóa | Không áp dụng | Không ai tạo lại | Deployment tạo Pod mới |
| Thêm bản sao | Chỉ thêm worker trong một máy | Tự chạy thêm, mỗi bản một cổng | `k scale`, chung một địa chỉ qua Service |
| Máy tắt | Dừng hết | Dừng hết | Dừng hết (cụm chỉ có 1 node) |

## Điểm cần nói khi demo

- Deployment khai báo trạng thái mong muốn (`replicas: 1`); K8s liên tục đưa thực tế về đúng khai báo.
- Service là địa chỉ cố định: Pod đổi tên và đổi IP nhưng địa chỉ truy cập không đổi.
- File YAML là khai báo; `kubectl apply` đưa khai báo đó vào cụm.

## Dọn dẹp

```bash
kind delete cluster --name nginx-local
kubectl config use-context <context ghi ở bước 0>   # tạo cụm kind đã tự đổi context hiện tại
```

## Lỗi thường gặp

| Hiện tượng | Cách xử lý |
|---|---|
| Pod `ErrImagePull` / `ImagePullBackOff` | Chưa nạp image: chạy lại bước `kind load docker-image ...` |
| Node `NotReady` | Chờ vài giây rồi `k get nodes` lại |
| `curl` bị từ chối kết nối | Kiểm tra Pod `1/1 Running` và cụm được tạo **bằng `--config 03-k8s/kind-config.yaml`** (thiếu config thì không có ánh xạ cổng 8083) |
| `address already in use` khi tạo cụm | Cổng 8083 đang bị dùng: `ss -ltnp \| grep 8083` |
