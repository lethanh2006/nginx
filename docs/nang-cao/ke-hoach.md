# Nginx Local Lab Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Triển khai và kiểm tra cùng một trang HTML bằng Nginx trực tiếp, Docker và Kubernetes local trên máy Linux Mint của người dùng.

**Architecture:** Thực hành lần lượt trên ba cổng local riêng. Docker Engine chạy container Nginx và cụm kind một node; ứng dụng Kubernetes bắt đầu với một Pod, truy cập qua Service và port-forward.

**Tech Stack:** Linux Mint 22.3, Nginx, Docker Engine, Docker Compose dạng plugin với lệnh `docker compose`, kind, kubectl, HTML và YAML.

**Spec:** [Khái niệm và thiết kế bài thực hành](thiet-ke.md). Đọc thiết kế trước khi thực hiện kế hoạch.

## Global Constraints

- Máy đích: Linux Mint 22.3, RAM 20 GB, CPU yếu; kiểm tra kiến trúc và số nhân trước khi chọn binary.
- Một node kind tên `nginx-local`; context `kind-nginx-local`; namespace `nginx-lab`.
- Một Pod Nginx ban đầu; tạm tăng lên hai trong bài thử, sau đó trả về một.
- Linux bind `127.0.0.1:8081`; Docker publish `127.0.0.1:8082:80`; Kubernetes port-forward `127.0.0.1:8083:80`.
- Compose project `nginx-local-lab`, service `nginx`; Deployment và Service `nginx`; nhãn `app: nginx-lab`.
- Image ứng dụng `nginx-local-lab:v1` và `nginx-local-lab:v2`; không ghi đè v1, không dùng `latest`.
- Nginx trong image dùng một worker; Docker CPU `0.25`, RAM `128m`.
- Docker Engine từ `28.0.0` trở lên; Compose plugin v2 hoặc v5 tương thích với Engine, dùng lệnh `docker compose`.
- Kubernetes CPU request `50m`, limit `250m`; RAM request `64Mi`, limit `128Mi` mỗi container Nginx.
- Các giá trị probe áp dụng đúng bảng cấu hình trong thiết kế. Giới hạn Nginx không phải giới hạn toàn cụm kind.
- Nội dung kiểm tra lần lượt là `nginx-local-lab v1` và `nginx-local-lab v2`.
- Không thay thế cấu hình hoặc gỡ công cụ có sẵn mà chưa xác định ảnh hưởng cụ thể. Không dọn Docker bằng prune toàn bộ.
- File và đường dẫn trong kế hoạch là đầu ra của bước triển khai, chưa tồn tại chỉ vì được liệt kê ở đây.

## Review Focus

1. Mint có mã `zena` nhưng kho Docker phải dùng nền Ubuntu `noble`; kiểm tra ở Task 1 và Task 3.
2. Cổng, tên tài nguyên hoặc cấu hình đã tồn tại; kiểm tra trước khi tạo, bảo toàn trạng thái cũ ở Task 1, Task 2 và Task 6.
3. Image có trên Docker host nhưng chưa có trong kind; xác nhận nạp image và Pod không báo lỗi pull ở Task 4 và Task 5.
4. Port-forward kết thúc khi Pod đích thay đổi; tách việc kiểm tra rollout khỏi việc khởi động lại đường truy cập ở Task 5.
5. Cập nhật live khác manifest hoặc rollback mất cấu hình cũ; dùng image bất biến và giữ đồng bộ manifest ở Task 5.

## Cấu trúc file dự kiến

```text
README.md
site/v1/index.html             Nội dung nginx-local-lab v1
site/v2/index.html             Nội dung nginx-local-lab v2
config/nginx.conf             Cấu hình đầy đủ cho image, Compose và ConfigMap
linux/nginx-local-lab.conf     Server block riêng cho Nginx trên Mint
docker/Dockerfile              Build image v1 hoặc v2 từ cùng công thức
docker/compose.yaml            Chạy image lab với cổng và giới hạn tài nguyên
kind/config.yaml               Cụm đúng một node control plane
k8s/namespace.yaml             Namespace nginx-lab
k8s/configmap-v1.yaml          Sinh từ config/nginx.conf, tên nginx-config-v1
k8s/deployment.yaml            Deployment nginx
k8s/service.yaml               Service nginx loại ClusterIP
docs/preflight.md              Hiện trạng máy và tài nguyên có sẵn
docs/lab-versions.md           Phiên bản công cụ, image nền, node digest và image ID
docs/lab-results.md            Kết quả thực tế, log ngắn và cách khôi phục
```

Đường dẫn trên tính từ gốc dự án `/mnt/data/nginx`. Bản cài trực tiếp dùng thư mục `/srv/nginx-local-lab/html` và cấu hình `/etc/nginx/conf.d/nginx-local-lab.conf`. Chỉ cấu hình và nội dung cần thiết mới được chép ra ngoài dự án khi triển khai.

Kế hoạch dùng kiểm tra HTTP, cấu hình và trạng thái thực tế. Không thêm bộ unit test cho trang HTML tĩnh hoặc chỉ để kiểm lại nội dung manifest.

## Task 1 Kiểm tra máy và chốt phiên bản

**Files:** Tạo `docs/preflight.md`, `docs/lab-versions.md` và khung `docs/lab-results.md`.

**Interfaces:** Nhận thông tin máy thực tế; cung cấp kiến trúc, công cụ có thể tái sử dụng, cổng còn trống, phiên bản tương thích và trạng thái cần khôi phục cho các task sau.

- [ ] Đọc `/etc/os-release`; xác nhận Mint 22.3 và `UBUNTU_CODENAME=noble`. Nếu khác thông tin người dùng, ghi nhận trước khi chọn kho gói.
- [ ] Đọc `uname -m`, `lscpu`, `free -h` và `df -h /`. Ghi rõ số CPU logic, RAM khả dụng và dung lượng trống; khoảng 10 GB là ngân sách khởi đầu của lab.
- [ ] Kiểm tra Nginx, Docker Engine, Compose, kind và kubectl có sẵn hay chưa. Chỉ chạy truy vấn phiên bản/trạng thái khi công cụ tồn tại; công cụ thiếu được ghi là chưa cài.
- [ ] Kiểm tra `ss -ltn`, trạng thái dịch vụ Nginx và các container hiện tại. Xác định ai đang dùng 8081, 8082, 8083, các tên project/cụm và đường dẫn đích. Nếu trùng, giải quyết hoặc điều chỉnh đồng bộ thiết kế trước khi tạo tài nguyên.
- [ ] Nếu đã có Kubernetes, ghi context hiện tại và chỉ đọc danh sách context. Khi tạo kind sau này, khôi phục context ban đầu nếu lệnh tạo đã đổi nó; thao tác lab luôn có `--context kind-nginx-local`.
- [ ] Chọn bản ổn định tương thích với kiến trúc: Nginx từ kho gói phù hợp, Docker Engine từ `28.0.0`, Compose plugin v2 hoặc v5, kind, node image được release kind hỗ trợ, kubectl cùng minor với Kubernetes đã chọn. Ghim phiên bản công cụ và kiểm tra checksum binary tải về; ghim image nền Nginx và node image theo digest. Ghi nguồn tải và phiên bản vào `docs/lab-versions.md` trước khi dùng.
- [ ] Kiểm tra đầu ra: báo cáo đủ hiện trạng, xung đột đã được xử lý, và có thể chỉ ra phiên bản chính xác sẽ cài hoặc tái sử dụng. Không chạy nâng cấp toàn hệ thống để chuẩn bị lab.

## Task 2 Nginx trực tiếp trên Mint

**Files:** Tạo `site/v1/index.html`, `linux/nginx-local-lab.conf`; cập nhật `docs/lab-results.md`. Khi triển khai, chép vào `/srv/nginx-local-lab/html/index.html` và `/etc/nginx/conf.d/nginx-local-lab.conf`.

**Interfaces:** Dùng hiện trạng Task 1. Cung cấp nội dung v1 dùng chung, endpoint `127.0.0.1:8081` và cấu hình host có thể khôi phục riêng.

- [ ] Tạo trang HTML tối giản, UTF-8, có tiêu đề bài thực hành và chuỗi `nginx-local-lab v1` trong nội dung hiển thị.
- [ ] Nếu chưa có Nginx, cài phiên bản đã ghi ở Task 1. Ghi nhận việc gói có thể tự khởi động server mặc định cổng 80; sao lưu và vô hiệu hóa cấu hình mặc định mới, rồi kiểm tra listener. Nếu đã có Nginx, giữ nguyên các server block hiện hữu.
- [ ] Tạo thư mục HTML riêng, chép v1 vào đó, đặt quyền để worker đọc được. Không dùng quyền `777`. Không ghi đè `/var/www/html` của ứng dụng khác.
- [ ] Tạo server block lắng nghe `127.0.0.1:8081`, root `/srv/nginx-local-lab/html`, index `index.html`; log riêng tại `/var/log/nginx/nginx-local-lab.access.log` và `/var/log/nginx/nginx-local-lab.error.log`.
- [ ] Xác nhận file cấu hình chính đang include `conf.d/*.conf`. Sao lưu mọi file có sẵn trước khi sửa; lưu đường dẫn backup và trạng thái dịch vụ ban đầu vào báo cáo.
- [ ] Chạy `sudo nginx -t`; chỉ khởi động hoặc reload khi thành công. Nếu lỗi, sửa file lab hoặc khôi phục backup trước khi thử tiếp.
- [ ] Kiểm tra HTTP bằng hai lệnh bên dưới. Kỳ vọng mã `200` và nội dung có `nginx-local-lab v1`; kiểm tra log có request tương ứng và cổng 8081 chỉ bind loopback.

```bash
curl --silent --show-error --output /dev/null --write-out '%{http_code}\n' http://127.0.0.1:8081/
curl --fail --silent --show-error http://127.0.0.1:8081/
```

- [ ] Kết thúc chặng: gỡ hoặc tạm chuyển riêng file server block lab ra khỏi include, kiểm tra rồi reload để đóng cổng 8081. Chỉ dừng cả dịch vụ nếu nó được cài riêng cho lab và không phục vụ ứng dụng khác.

## Task 3 Chạy cùng trang web bằng Docker

**Files:** Tạo `config/nginx.conf`, `docker/Dockerfile`, `docker/compose.yaml`; cập nhật phiên bản và kết quả.

**Interfaces:** Nhận `site/v1/index.html` của Task 2. Cung cấp image `nginx-local-lab:v1` cho Task 4 và endpoint `127.0.0.1:8082`.

- [ ] Cài hoặc tái sử dụng Docker Engine và Compose plugin theo phiên bản Task 1; Engine có sẵn phải đạt mức tối thiểu `28.0.0`. Với kho Docker cho Mint, kiểm tra URL Ubuntu và suite `noble`; không đưa `zena` vào URL kho. Nếu có gói xung đột hoặc Engine cũ hơn, xác định ảnh hưởng trước khi thay thế hay nâng cấp.
- [ ] Xác nhận `docker version`, `docker info` và `docker compose version` truy cập được Engine. Thống nhất cách truy cập Docker cho người chạy lab; không chạy lệnh bằng sudo rồi để lại file dự án thuộc root.
- [ ] Tạo cấu hình Nginx đầy đủ dùng một worker, server cổng 80, root `/usr/share/nginx/html`, access log stdout và error log stderr. Giữ cấu hình này làm nguồn chung cho image, Compose và ConfigMap.
- [ ] Tạo Dockerfile với build arg `NGINX_BASE_IMAGE` bắt buộc lấy giá trị đã ghim trong báo cáo phiên bản; build arg `CONTENT_VERSION` chọn `v1` hoặc `v2`. Copy HTML từ `site/<CONTENT_VERSION>/index.html` và cấu hình từ `config/nginx.conf`. Build context là gốc dự án, Nginx chạy foreground.
- [ ] Build `nginx-local-lab:v1`, ghi image ID, rồi chạy kiểm tra `nginx -t` bằng container tạm từ image đó. Kỳ vọng kiểm tra cấu hình thành công trước khi publish cổng.
- [ ] Khai báo Compose service `nginx`, image v1, cổng `127.0.0.1:8082:80`, bind mount `../config/nginx.conf:/etc/nginx/nginx.conf:ro`, `cpus: 0.25`, `mem_limit: 128m`, `restart: "no"`. Luôn dùng project `nginx-local-lab`.
- [ ] Chạy các lệnh kiểm tra và khởi động dưới đây. `config` phải thành công; HTTP phải trả `200` và nội dung v1. Kiểm tra `docker compose ... logs` để thấy request.

```bash
docker compose -p nginx-local-lab -f docker/compose.yaml config
docker compose -p nginx-local-lab -f docker/compose.yaml up -d
curl --silent --show-error --output /dev/null --write-out '%{http_code}\n' http://127.0.0.1:8082/
curl --fail --silent --show-error http://127.0.0.1:8082/
```

- [ ] Kiểm tra container inspect: HostIp của cổng publish là `127.0.0.1`, giới hạn CPU và memory đúng cấu hình. Dùng `docker stats --no-stream` quan sát tài nguyên; không phát tải lớn.
- [ ] Chạy Compose `down`, rồi `up -d` bằng cùng project và file. Xác nhận endpoint vẫn trả v1 vì nội dung nằm trong image. Sau khi đạt, `down` để dành tài nguyên cho bài Kubernetes; giữ lại image v1.

## Task 4 Triển khai Nginx trên kind một node

**Files:** Tạo `kind/config.yaml`, `k8s/namespace.yaml`, `k8s/configmap-v1.yaml`, `k8s/deployment.yaml`, `k8s/service.yaml`; cập nhật báo cáo.

**Interfaces:** Dùng Docker Engine, image v1 và cấu hình chung từ Task 3. Cung cấp Deployment/Service `nginx` trong namespace `nginx-lab`, context `kind-nginx-local`.

- [ ] Cài hoặc tái sử dụng kind và kubectl theo Task 1. Tạo cấu hình kind đúng một node role `control-plane`, API server bind `127.0.0.1`, dùng node image đã ghim. Không thêm worker, Ingress hoặc các add-on giám sát.
- [ ] Tạo cụm tên `nginx-local`; xác nhận `kubectl --context kind-nginx-local get nodes` chỉ có một node và đợi Ready với timeout 180 giây. Xác nhận node cho phép lập lịch workload; nếu Pending thì xem taint và sự kiện trước khi thay đổi.
- [ ] Khôi phục context mặc định ban đầu nếu đã có, rồi tiếp tục chỉ định context lab trong mọi lệnh. Kiểm tra API server của context lab trỏ về cụm local vừa tạo.
- [ ] Nạp image bằng `kind load docker-image nginx-local-lab:v1 --name nginx-local`. Không giả định image trên Docker host tự xuất hiện trong runtime của node.
- [ ] Tạo manifest namespace `nginx-lab`, kiểm tra rồi apply namespace trước. Sinh ConfigMap `nginx-config-v1` từ `config/nginx.conf`, key `nginx.conf`, namespace `nginx-lab`; lưu YAML để dùng lại.
- [ ] Tạo Deployment `nginx`, nhãn và selector `app: nginx-lab`, replicas 1, image v1, `imagePullPolicy: IfNotPresent`, cổng container 80. Mount key ConfigMap tại `/etc/nginx/nginx.conf` bằng subPath chỉ đọc.
- [ ] Đặt resources đúng thiết kế; readiness GET `/`: initialDelaySeconds 2; liveness GET `/`: initialDelaySeconds 10; cả hai periodSeconds 10, timeoutSeconds 2, failureThreshold 3. Dùng RollingUpdate `maxSurge: 1`, `maxUnavailable: 0`, `revisionHistoryLimit: 2`.
- [ ] Tạo Service `nginx` loại ClusterIP, selector `app: nginx-lab`, port 80 và targetPort 80. Không dùng NodePort hoặc LoadBalancer cho bài cơ bản.
- [ ] Kiểm tra server-side dry-run các manifest còn lại trong namespace đã tồn tại, sau đó apply. Chờ rollout hoàn tất; xác nhận đúng một Pod `1/1 Running`, không có lỗi pull image và ConfigMap được mount đúng.

```bash
kubectl --context kind-nginx-local -n nginx-lab rollout status deployment/nginx --timeout=180s
kubectl --context kind-nginx-local -n nginx-lab get pods,services
```

- [ ] Mở terminal thứ nhất, từ gốc dự án chạy port-forward. Giữ terminal này hoạt động; trong terminal thứ hai kiểm tra HTTP 200 và nội dung v1 trên cổng 8083.

```bash
kubectl --context kind-nginx-local -n nginx-lab port-forward --address 127.0.0.1 service/nginx 8083:80
```

- [ ] Kiểm tra listener 8083 chỉ có địa chỉ loopback. Ghi tài nguyên quan sát được bằng `top` và `docker stats --no-stream`; nếu CPU liên tục bận ở trạng thái nghỉ, xem nguyên nhân trước khi làm bài tăng bản sao.

## Task 5 Tạo lại Pod, tăng bản sao và cập nhật

**Files:** Tạo `site/v2/index.html`; cập nhật `k8s/deployment.yaml`, `docs/lab-versions.md`, `docs/lab-results.md`.

**Interfaces:** Dùng cụm và v1 đã hoạt động. Kết thúc task ở replicas 1, image v1, cấu hình v1; lưu bằng chứng v2 đã từng chạy và rollback thành công.

- [ ] Ghi tên và UID Pod hiện tại, xóa đúng Pod đó trong namespace/context lab, chờ Deployment Ready trở lại. Xác nhận Pod mới có UID khác và replicas vẫn là 1. Nếu port-forward cũ kết thúc, chạy lại rồi kiểm tra nội dung v1.
- [ ] Scale Deployment lên 2; chờ hai Pod Ready. Xác nhận bằng danh sách Pod, không dùng port-forward để kết luận cân bằng tải. Scale lại về 1 và giữ `replicas: 1` trong manifest.

```bash
kubectl --context kind-nginx-local -n nginx-lab scale deployment/nginx --replicas=2
kubectl --context kind-nginx-local -n nginx-lab rollout status deployment/nginx --timeout=180s
kubectl --context kind-nginx-local -n nginx-lab get pods -l app=nginx-lab
kubectl --context kind-nginx-local -n nginx-lab scale deployment/nginx --replicas=1
kubectl --context kind-nginx-local -n nginx-lab rollout status deployment/nginx --timeout=180s
```

- [ ] Tạo HTML v2 có chuỗi `nginx-local-lab v2`. Build image `nginx-local-lab:v2` bằng cùng Dockerfile và image nền đã ghim; kiểm tra cấu hình, ghi image ID, rồi nạp v2 vào cụm có tên `nginx-local`.
- [ ] Đổi image trong `k8s/deployment.yaml` sang v2 và apply với context/namespace lab. Chờ rollout; khởi động lại port-forward khi cần. Xác nhận HTTP 200 và nội dung v2.
- [ ] Xem rollout history; dùng rollout undo để trở lại revision v1 vừa giữ. Chờ rollout thành công, xác nhận image và nội dung v1. Cập nhật manifest về v1 để file lưu trên đĩa khớp trạng thái cuối.

```bash
kubectl --context kind-nginx-local -n nginx-lab rollout history deployment/nginx
kubectl --context kind-nginx-local -n nginx-lab rollout undo deployment/nginx
kubectl --context kind-nginx-local -n nginx-lab rollout status deployment/nginx --timeout=180s
```

- [ ] Bài này chỉ thay HTML nên ConfigMap vẫn là `nginx-config-v1`. Ghi rõ quy trình nếu sau này đổi cấu hình: tạo ConfigMap phiên bản mới, cập nhật tham chiếu trong Pod template và giữ ConfigMap cũ cho rollback. Không sửa âm thầm nội dung ConfigMap v1.
- [ ] Ghi bảng kết quả: tạo lại Pod, scale 2 rồi 1, v1 → v2 → v1, HTTP sau từng lần nối lại port-forward. Nếu một kiểm tra chưa đạt, giữ nguyên trạng thái và ghi lỗi thay vì đánh dấu hoàn thành.

## Task 6 Dọn lab và hoàn tất hướng dẫn vận hành

**Files:** Cập nhật `README.md`, `docs/lab-results.md`; giữ các manifest, cấu hình và phiên bản đã chốt.

**Interfaces:** Dùng danh sách tài nguyên và backup của Task 1–5. Đầu ra là máy đã trả lại tài nguyên lab, ứng dụng khác được giữ nguyên và có thể dựng lại lab từ file đã lưu.

- [ ] Kết thúc terminal port-forward bằng Ctrl+C; kiểm tra cổng 8083 được giải phóng.
- [ ] Dọn Compose bằng đúng project và file dưới đây, kể cả khi đã dừng ở Task 3. Xác nhận container/network của project lab không còn và cổng 8082 đã đóng.
- [ ] Xóa đúng cụm kind `nginx-local`. Kiểm tra tên cụm không còn trong `kind get clusters` và container node lab không còn. Giữ image ứng dụng để có thể tạo lại; muốn dọn image thì kiểm tra chúng không được ứng dụng khác sử dụng rồi xóa đúng tag lab.

```bash
docker compose -p nginx-local-lab -f docker/compose.yaml down
kind delete cluster --name nginx-local
```

- [ ] Với Nginx trực tiếp, gỡ riêng server block lab và reload sau `nginx -t`. Nếu có backup bị thay đổi, khôi phục theo báo cáo; giữ trạng thái dịch vụ ban đầu. Không gỡ Nginx hoặc Docker dùng chung để kết thúc lab.
- [ ] Kiểm tra 8081, 8082, 8083 không còn listener của lab; đối chiếu dịch vụ, container và context trước/sau. Giữ HTML trong dự án; chỉ xóa bản tại `/srv/nginx-local-lab` khi đã xác nhận đó là thư mục được tạo riêng cho bài này.
- [ ] Hoàn thiện kết quả với phiên bản thực tế, HTTP đã quan sát, giới hạn tài nguyên đã kiểm tra và cách dựng lại. Chỉ ghi “đã triển khai” cho môi trường có bằng chứng thực thi đạt yêu cầu.

## Tra lỗi khi thực hành

| Hiện tượng | Kiểm tra trước | Hướng xử lý |
|---|---|---|
| Cổng bị chiếm | `ss -ltnp`, container đang chạy | Xác định ứng dụng đang dùng; không tự dừng dịch vụ khác |
| Nginx không khởi động | `nginx -t`, error log | Sửa hoặc khôi phục file cấu hình trước khi reload |
| HTTP 403 hoặc 404 | Root, file index và quyền đọc thư mục | So sánh đường dẫn host/container với cấu hình đúng môi trường |
| Docker báo không đủ quyền | User và quyền truy cập Engine | Dùng cách truy cập Engine đã thống nhất; không mở quyền socket cho mọi người |
| ImagePullBackOff hoặc ErrImagePull | Image tag, `IfNotPresent`, bước kind load | Nạp đúng image vào đúng cụm, sau đó thử lại Pod |
| Pod Pending | Describe Pod, sự kiện, tài nguyên, taint | Xác định nguyên nhân; không tăng số node chỉ để bỏ qua lỗi |
| CrashLoopBackOff | Log container hiện tại và lần trước, cấu hình mount | Kiểm tra cấu hình Nginx và tài nguyên trước khi thay giới hạn |
| Rollout xong nhưng localhost mất kết nối | Terminal port-forward và Pod đích | Chạy lại port-forward rồi kiểm tra HTTP |
| CPU vẫn bận sau khi scale về 0 | `top`, `docker stats` | Control plane vẫn chạy; xóa đúng cụm khi cần trả lại tài nguyên |

## Cách đọc trạng thái của kế hoạch

Checkbox chỉ được đánh dấu sau khi đã thực thi và kiểm tra đầu ra. Việc viết tài liệu không đồng nghĩa các bước đã chạy.
