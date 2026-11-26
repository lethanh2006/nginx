# Khái niệm và thiết kế bài thực hành Nginx local

Ngày lập: 26/11/2026. Máy đích: Linux Mint 22.3, RAM 20 GB, CPU yếu theo thông tin người dùng cung cấp; chưa xác định model CPU và số nhân.

Bài thực hành triển khai cùng một trang HTML theo thứ tự **Linux trực tiếp → Docker → Kubernetes local**. Mục tiêu là hiểu cách chạy, cấu hình và vận hành Nginx ở từng môi trường. Cụm Kubernetes dùng **kind một node**, bắt đầu với **một Pod Nginx** để giữ tải nhỏ.

## 1. Các định nghĩa cần biết trước

### Triển khai và Nginx

**Triển khai — deploy** là chuẩn bị môi trường, đưa ứng dụng và cấu hình vào đó, khởi động ứng dụng rồi xác nhận nó hoạt động đúng.

**Nginx**, đọc gần như “engine x”, là phần mềm máy chủ web. Khi trình duyệt yêu cầu một trang, Nginx có thể đọc file HTML, CSS hoặc ảnh và trả về cho trình duyệt. Đây là **phục vụ nội dung tĩnh**.

Nginx còn có thể nhận yêu cầu rồi chuyển tới một ứng dụng phía sau, chẳng hạn ứng dụng Node.js. Vai trò này gọi là **reverse proxy**. Nếu phân phối yêu cầu giữa nhiều máy chủ ứng dụng, nó làm nhiệm vụ **cân bằng tải**. Bài đầu chỉ phục vụ HTML; reverse proxy là phần mở rộng sau. [Hướng dẫn Nginx](https://nginx.org/en/docs/beginners_guide.html), [cân bằng tải với Nginx](https://nginx.org/en/docs/http/load_balancing.html).

**Port — cổng** phân biệt các điểm nhận kết nối trên cùng một máy. Trong `http://127.0.0.1:8081`, `127.0.0.1` là chính máy đang sử dụng và `8081` là cổng. Dịch vụ chỉ lắng nghe trên địa chỉ này được truy cập từ máy đó.

**Reload** là yêu cầu Nginx đọc lại cấu hình; **restart** là dừng rồi khởi động lại dịch vụ. Luôn kiểm tra `nginx -t` trước khi reload. Lệnh này kiểm tra cú pháp và khả năng mở các file cấu hình tham chiếu tới. [Tham số dòng lệnh Nginx](https://nginx.org/en/docs/switches.html).

### Docker

| Khái niệm | Ý nghĩa | Ví dụ trong bài |
|---|---|---|
| Image | Gói ứng dụng và các thành phần cần để khởi chạy | Image có Nginx và trang HTML |
| Container | Một phiên chạy từ image, có môi trường được cô lập | Một Nginx đang phục vụ website |
| Docker Engine | Phần mềm tạo và quản lý container trên Mint | Chạy container Nginx và node của kind |
| Dockerfile | Công thức tạo image | Chọn image nền, chép HTML và cấu hình |
| Docker Compose | Khai báo cách chạy container trong file YAML | Tên image, ánh xạ cổng và giới hạn tài nguyên |
| Bind mount | Gắn đường dẫn trên máy vào container | Đưa file cấu hình Nginx vào container ở chế độ chỉ đọc |

Container Linux dùng chung kernel của máy chủ; máy ảo có kernel riêng. Trong phương án này, Docker Engine chạy trực tiếp trên Mint. [Container và máy ảo](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/), [Docker Compose](https://docs.docker.com/compose/), [bind mount](https://docs.docker.com/engine/storage/bind-mounts/).

Dùng Compose dạng plugin với lệnh `docker compose`; cả Compose v2 và v5 đều dùng giao diện lệnh này. Phiên bản cụ thể được ghi lại lúc triển khai. [Lịch sử phiên bản Compose](https://docs.docker.com/compose/intro/history/).

Ví dụ ánh xạ `127.0.0.1:8082:80`: trình duyệt kết nối cổng `8082` trên máy Mint, Docker chuyển kết nối tới cổng `80` trong container. Hai cổng có vai trò khác nhau. [Ánh xạ cổng Docker](https://docs.docker.com/engine/network/port-publishing/).

### Kubernetes

**Kubernetes — K8s** quản lý ứng dụng container theo trạng thái mong muốn. Ví dụ, khai báo cần một bản sao Nginx; nếu Pod bị xóa, bộ điều khiển sẽ tạo Pod thay thế để đưa số bản sao về một.

| Thành phần | Vai trò |
|---|---|
| Cluster — cụm | Toàn bộ môi trường Kubernetes; cụm local có thể chỉ có một node |
| Node | Môi trường chạy các thành phần Kubernetes và Pod |
| Control plane | Điều khiển cụm, lưu và theo dõi trạng thái mong muốn |
| Pod | Đơn vị triển khai nhỏ nhất; trong bài này chứa một container Nginx |
| Deployment | Quản lý việc triển khai, cập nhật và số bản sao Pod |
| Replica | Một bản sao Pod do Deployment quản lý |
| Service | Tạo địa chỉ và tên truy cập ổn định tới các Pod được chọn bằng nhãn |
| Namespace | Nhóm tài nguyên trong cụm; bài này dùng `nginx-lab` |
| ConfigMap | Lưu cấu hình không bí mật, ở đây là cấu hình Nginx |
| Manifest | File YAML mô tả tài nguyên Kubernetes |
| kubectl | Công cụ dòng lệnh gửi yêu cầu tới Kubernetes |

Xem [các khái niệm Kubernetes](https://kubernetes.io/docs/concepts/index.html) và [các thành phần cụm](https://kubernetes.io/docs/concepts/overview/components/).

**kind** là công cụ chạy Kubernetes local bằng các container đóng vai trò node. Trong node kind, runtime như containerd quản lý các container của Pod; không cần cài Docker Engine bên trong Pod. [kind Quick Start](https://kind.sigs.k8s.io/docs/user/quick-start/).

**Port-forward** tạo kết nối từ một cổng local tới ứng dụng trong cụm. Kết nối tồn tại khi lệnh đang chạy và có thể kết thúc khi Pod đích bị thay thế; khi đó cần chạy lại lệnh. Đây là cách truy cập cho bài lab. [Kubernetes port-forward](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/).

## 2. Mục tiêu và phạm vi

Sau bài thực hành, người học có thể:

1. Giải thích Nginx đang chạy ở đâu trong mỗi mô hình.
2. Triển khai cùng nội dung HTML ở cả ba môi trường.
3. Kiểm tra cấu hình, xem log, xác định cổng và dừng đúng thành phần.
4. Quan sát Deployment tạo lại Pod và thay đổi số bản sao từ một lên hai.
5. Cập nhật nội dung từ v1 sang v2, khôi phục v1 và dọn tài nguyên bài lab.

Giai đoạn đầu chỉ dùng HTTP trên máy local. Domain, HTTPS, reverse proxy tới backend, Ingress, cơ sở dữ liệu và hệ thống giám sát sẽ được xem xét sau khi ba bài cơ bản hoạt động.

Điều cần tránh là cấu hình dùng quá nhiều CPU, đụng dịch vụ có sẵn, hoặc nhầm hai Pod trên một máy với khả năng chịu lỗi ở cấp máy chủ.

## 3. Phương án đã chọn và đánh đổi

| Phương án | Điểm phù hợp | Đánh đổi | Quyết định |
|---|---|---|---|
| Docker Engine và kind một node | Tận dụng Docker của bài trước, đủ học Deployment và Service | Control plane và ứng dụng cùng dùng một node | Chọn cho giai đoạn đầu |
| kind nhiều node | Có thể học phân bố Pod giữa các node | Thêm tiến trình Kubernetes và tải CPU | Để phần mở rộng |
| Kubernetes trong nhiều máy ảo | Học quản trị từng máy và mạng giữa các máy | Thêm hệ điều hành và công việc vận hành | Chưa đưa vào lab này |

Người dùng đã đồng ý hướng ba bài tuần tự và yêu cầu quy mô nhỏ. Các tên tài nguyên, cổng, giới hạn tài nguyên và cấu trúc file bên dưới là lựa chọn thiết kế để cụ thể hóa hướng đó.

Linux Mint 22.3 dùng nền Ubuntu 24.04. Khi cấu hình kho Docker, dùng bản nền Ubuntu `noble`, tránh lấy nhầm mã Mint `zena`. Docker không kiểm thử chính thức các bản dẫn xuất như Mint; cần xác nhận gói và kiến trúc thực tế trước khi cài. [Linux Mint 22.3](https://www.linuxmint.com/rel_zena.php), [cài Docker Engine](https://docs.docker.com/engine/install/ubuntu/).

## 4. Mô hình triển khai

Ba mô hình cùng nằm trên máy Mint và được thực hành lần lượt:

```text
Bài Linux
Trình duyệt → 127.0.0.1:8081 → Nginx của hệ điều hành → HTML

Bài Docker
Trình duyệt → 127.0.0.1:8082 → container Nginx cổng 80 → HTML

Bài Kubernetes
Trình duyệt → 127.0.0.1:8083 → kubectl port-forward → Pod Nginx cổng 80
                                                    trong node kind
```

Trong bài Kubernetes, Deployment quản lý Pod, Service chọn các Pod mang nhãn `app: nginx-lab`, còn ConfigMap cung cấp cấu hình Nginx. Lệnh port-forward tới Service chọn một Pod phía sau; truy cập bằng lệnh này không phải phép thử cân bằng tải giữa hai Pod.

Kubernetes một node vẫn có các thành phần điều khiển và chi phí tài nguyên riêng. Nếu máy Mint tắt, toàn bộ lab dừng. Hai bản sao trên cùng node không cung cấp dự phòng khi máy hỏng.

## 5. Cấu hình nhỏ cho máy hiện tại

| Hạng mục | Giá trị khởi đầu |
|---|---|
| Số node kind | 1, vai trò control plane và cho phép chạy workload |
| Số Pod Nginx | 1; tạm tăng lên 2 trong bài thử |
| Nginx worker trong image lab | 1 |
| Docker Engine | Từ `28.0.0` trở lên |
| Docker Nginx | Giới hạn CPU `0.25`, RAM `128m` |
| Kubernetes CPU mỗi container Nginx | Request `50m`, limit `250m` |
| Kubernetes RAM mỗi container Nginx | Request `64Mi`, limit `128Mi` |
| Readiness probe | HTTP GET `/` cổng 80; trễ 2 giây, chu kỳ 10 giây, timeout 2 giây, ngưỡng lỗi 3 |
| Liveness probe | HTTP GET `/` cổng 80; trễ 10 giây, chu kỳ 10 giây, timeout 2 giây, ngưỡng lỗi 3 |
| Cách truy cập Kubernetes | Service ClusterIP và port-forward `127.0.0.1:8083` |
| Dung lượng trống dự kiến | Dành khoảng 10 GB làm ngân sách lab ban đầu; kiểm tra lại khi tải image |

`50m` bằng 0,05 CPU; `250m` bằng 0,25 CPU. Request phục vụ việc lập lịch và phân chia tài nguyên, limit đặt giới hạn sử dụng. Đây là mức khởi đầu của bài lab, có thể điều chỉnh theo số liệu thực tế. [Tài nguyên container Kubernetes](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/), [giới hạn Docker](https://docs.docker.com/engine/containers/resource_constraints/).

Các giới hạn trên áp dụng cho Nginx, **không giới hạn toàn bộ cụm kind**. Trước khi triển khai cần xem `lscpu`, `free -h`, `df -h` và theo dõi `top` cùng `docker stats` khi chạy. Không cần thêm metrics-server chỉ để làm bài này.

Mức Docker Engine tối thiểu được chọn vì tài liệu Docker ghi nhận bản trước `28.0.0` có trường hợp máy cùng mạng lớp 2 truy cập được cổng đã publish vào localhost. [Phạm vi truy cập cổng Docker](https://docs.docker.com/engine/network/port-publishing/).

## 6. Quy ước dùng chung

| Đối tượng | Quy ước |
|---|---|
| Nội dung v1 | HTML có chuỗi `nginx-local-lab v1` |
| Nội dung v2 | HTML có chuỗi `nginx-local-lab v2` |
| Tên image ứng dụng local | `nginx-local-lab:v1`, `nginx-local-lab:v2` |
| Compose project | `nginx-local-lab` |
| Compose service | `nginx` |
| Tên cụm kind | `nginx-local` |
| kubectl context | `kind-nginx-local` |
| Namespace | `nginx-lab` |
| Deployment và Service | `nginx` |
| ConfigMap | `nginx-config-v1` |
| Nhãn chọn Pod | `app: nginx-lab` |
| Cổng trên Mint | Linux `8081`, Docker `8082`, Kubernetes `8083` |

Image v1 và v2 được build một lần, nạp vào kind bằng `kind load docker-image`, và dùng `imagePullPolicy: IfNotPresent`. Không dùng tag `latest`, không ghi đè image v1 khi tạo v2. Phiên bản công cụ, image nền và image node được chốt theo kiến trúc máy lúc triển khai, rồi ghi vào `docs/lab-versions.md`; image nền và node được ghim digest. [Nạp image vào kind](https://kind.sigs.k8s.io/docs/user/quick-start/#loading-an-image-into-your-cluster).

Nội dung HTML nằm trong image. Cấu hình Nginx nằm ở file riêng: Linux dùng file host, Docker bind mount chỉ đọc, Kubernetes dùng ConfigMap. Nếu đổi cấu hình Kubernetes, tạo ConfigMap có tên phiên bản mới rồi cập nhật Pod template; giữ bản cũ để rollback cùng cấu hình. Không giả định sửa ConfigMap sẽ tự reload Nginx.

Các cổng của lab chỉ bind vào `127.0.0.1`. Kiểm tra cả cấu hình mặc định khi cài Nginx mới vì gói có thể tự khởi động với cổng 80. Cấu hình mặc định mới phải được sao lưu và vô hiệu hóa trước khi nghiệm thu; cấu hình có sẵn của người dùng cần được ghi nhận và giữ nguyên. Nếu tên tài nguyên hoặc cổng đã thuộc ứng dụng khác, xử lý xung đột trước khi tiếp tục.

## 7. Lộ trình và điều kiện hoàn thành

| Chặng | Nội dung | Bằng chứng hoàn thành |
|---|---|---|
| Kiểm tra máy | OS, CPU, RAM, ổ đĩa, công cụ và cổng | Có báo cáo hiện trạng và phiên bản đã chọn |
| Linux | Cài Nginx, cấu hình server riêng, chép HTML và đọc log | `nginx -t` thành công; HTTP 200 và nội dung v1 trên cổng 8081 |
| Docker | Build image, chạy Compose, ánh xạ cổng, tạo lại container | HTTP 200 và nội dung v1 trên cổng 8082 sau khi tạo lại container |
| Kubernetes | Một node, một Pod, Deployment, Service, ConfigMap | Node Ready, Pod `1/1 Running`, HTTP 200 và nội dung v1 trên cổng 8083 |
| Vận hành | Tạo lại Pod, tăng bản sao, triển khai v2, rollback và dọn lab | Ghi nhận UID Pod thay đổi, hai Pod Ready, nội dung v2 rồi v1, tài nguyên lab được dọn |

Khi kiểm tra HTTP phải xác nhận cả mã trả về và chuỗi nội dung, tránh coi trang mặc định Nginx là kết quả bài lab. Sau khi đổi hoặc xóa Pod, khởi động lại port-forward nếu kết nối đã kết thúc.

Các thao tác Kubernetes chỉ định rõ `--context kind-nginx-local` và namespace `nginx-lab`. Dọn Compose theo đúng project; dọn kind theo đúng tên cụm. Không dùng thao tác prune toàn bộ Docker để dọn bài này.

## 8. Dừng, khôi phục và giới hạn bài học

- **Linux:** khôi phục HTML/cấu hình đã sao lưu, chạy `nginx -t`, rồi reload. Nếu Nginx đã phục vụ ứng dụng khác, chỉ gỡ server của lab; không dừng cả dịch vụ.
- **Docker:** dừng project Compose của lab; khôi phục bằng image v1 cùng cấu hình v1. Khi cần nghỉ ngắn có thể `stop`, khi kết thúc dùng `down` theo hướng dẫn triển khai.
- **Kubernetes:** kết thúc port-forward bằng Ctrl+C. Đưa Deployment về image v1 hoặc dùng rollout undo khi revision trước còn giữ; kiểm tra cả phiên bản ConfigMap. Đưa replicas về một sau bài thử.
- **Giải phóng cụm:** scale ứng dụng về 0 chỉ dừng workload, control plane vẫn chạy. Khi cần trả lại tài nguyên cụm cho máy, xóa cụm `nginx-local`; giữ manifest và image cần thiết để tạo lại, rồi nạp image lại vào cụm mới.

Xóa một Pod trong Deployment minh họa cơ chế duy trì số bản sao, không chứng minh khả năng chịu lỗi node. Bài cập nhật dùng RollingUpdate nhưng không đặt yêu cầu không gián đoạn cho đường truy cập port-forward. [Deployment và rollback](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/).

## 9. Những lựa chọn còn giao cho bước triển khai

Người triển khai chọn phiên bản ổn định tương thích của Docker Engine, Compose, kind, kubectl, node image và Nginx dựa trên máy thực tế, ghi rõ phiên bản và digest đã dùng. Với công cụ có sẵn, ưu tiên kiểm tra và tái sử dụng nếu tương thích.

Nếu máy có cấu hình mạng, Docker, Nginx hoặc Kubernetes trước đó, báo cáo phần xung đột cụ thể trước khi thay đổi phần đó. Các giá trị cổng, tên tài nguyên, một node, một Pod ban đầu và nội dung kiểm tra là hợp đồng của bài lab; nếu đổi cần cập nhật cả thiết kế và kế hoạch.

## 10. Tham khảo để học tiếp

- [Nginx Beginner’s Guide](https://nginx.org/en/docs/beginners_guide.html)
- [Docker Get Started](https://docs.docker.com/get-started/)
- [kind Configuration](https://kind.sigs.k8s.io/docs/user/configuration/)
- [Kubernetes ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Kubernetes probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
