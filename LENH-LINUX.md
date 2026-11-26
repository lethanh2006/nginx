# Học Linux qua bài Nginx

Mỗi lệnh được tách ra từng phần: **phần đó là gì, nghĩa là gì**. Mọi kết quả in trong file đều chạy thật trên máy này ngày 26/11/2026.

| Phần | Học gì | Mục |
|---|---|---|
| 1 | Các lệnh trong note (đã thực hành) | 1 – 14 |
| 2 | Nginx chạy trên Linux thế nào: từ lúc bật máy tới lúc trả trang | 15 – 21 |
| 3 | Linux và Docker: giống gì, khác gì, ưu nhược | 22 – 29 |
| | Tự kiểm tra | 30 |
| 4 | Kiến thức nền: Linux cơ bản, các lệnh dùng hằng ngày (đọc sau) | 31 – 47 |

**Học trước** mục 1 – 30: đó là các câu trong note. Phần 4 (mục 31 – 47) là kiến thức nền, đọc sau.

Học tiếp: [LENH-DOCKER.md](LENH-DOCKER.md) (Docker, Compose), rồi [LENH-K8S.md](LENH-K8S.md) (node, Pod, truy cập Pod).

---

# Phần 1. Các lệnh trong note (đã thực hành)

---

## 1. `curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8081/`

**Làm gì:** gọi trang web, bỏ nội dung đi, chỉ in ra mã trạng thái.

| Phần | Nghĩa |
|---|---|
| `curl` | Chương trình gửi yêu cầu HTTP, giống một trình duyệt chạy trong terminal |
| `-s` | Chế độ im lặng (silent): không in thanh tiến trình, không in thông báo lỗi |
| `-o /dev/null` | `-o` là ghi nội dung trả về vào file. `/dev/null` là "thùng rác": ghi gì vào cũng bị vứt |
| `-w '…'` | Sau khi gọi xong thì in thêm thông tin theo mẫu trong dấu nháy |
| `%{http_code}` | Mẫu này lấy ra mã trạng thái HTTP của lần gọi |
| `\n` | Xuống dòng |
| `'…'` | Nháy đơn: giữ nguyên chuỗi bên trong, không để shell xử lý ký tự đặc biệt |
| `http://` | Dùng giao thức HTTP |
| `127.0.0.1` | Địa chỉ "chính máy này" (loopback) |
| `:8081` | Cổng 8081 |
| `/` | Trang gốc |

| Kết quả in ra | Nghĩa |
|---|---|
| `200` | Thành công |
| `403` | Nginx hiểu yêu cầu nhưng từ chối, thường do không có quyền đọc file |
| `404` | Nginx trả lời nhưng không có file đó |
| `000` | Không kết nối được, vì không có ai nghe ở cổng đó. Trường hợp này curl thoát với mã `7` (xem bằng `echo $?`) |

---

## 2. `curl -i http://127.0.0.1:8081/whoami`

| Phần | Nghĩa |
|---|---|
| `-i` | In cả phần header của câu trả lời: dòng `HTTP/1.1 200 OK`, `Server: nginx/1.24.0`… |
| `/whoami` | Đường dẫn được cấu hình để trả về tên máy |

---

## 3. `ss -ltn | grep 8081`

**Làm gì:** xem có chương trình nào đang **nghe** ở cổng 8081 không.

| Phần | Nghĩa |
|---|---|
| `ss` | Công cụ xem các socket (kết nối mạng) |
| `-l` | Chỉ hiện socket **đang nghe** (listening) |
| `-t` | Chỉ hiện kết nối **TCP** (HTTP chạy trên TCP) |
| `-n` | In **số** cổng, không đổi thành tên. Ví dụ in `80` chứ không in `http` |
| `\|` | Ống (pipe): đưa kết quả của lệnh bên trái vào làm đầu vào cho lệnh bên phải |
| `grep 8081` | Chỉ giữ những dòng có chữ `8081` |
| thêm `-p` (`sudo ss -ltnp`) | In thêm **tiến trình nào** đang giữ cổng. Cần `sudo` |

Kết quả trên máy:

```text
State  Recv-Q Send-Q Local Address:Port  Peer Address:Port
LISTEN 0      511        127.0.0.1:8081       0.0.0.0:*
```

| Cột | Nghĩa |
|---|---|
| `State` = `LISTEN` | Đang chờ kết nối |
| `Recv-Q` = `0` | Số kết nối đang xếp hàng chờ. 0 nghĩa là không ai phải chờ |
| `Send-Q` = `511` | Hàng chờ dài tối đa bao nhiêu. Trên Linux, Nginx mặc định là 511 |
| `Local Address:Port` = `127.0.0.1:8081` | Đang nghe ở đâu. `127.0.0.1` thì chỉ máy này vào được. `0.0.0.0` thì mọi địa chỉ của máy, nên máy khác cũng vào được |
| `Peer Address:Port` = `0.0.0.0:*` | Đầu bên kia của kết nối. Socket đang nghe thì chưa nối với ai, nên hiện `*` |

---

## 4. `sudo nginx -t`

**Làm gì:** kiểm tra cấu hình **trước khi** nạp vào Nginx đang chạy.

| Phần | Nghĩa |
|---|---|
| `sudo` | Chạy lệnh bằng quyền root (quản trị) |
| `nginx` | Chính chương trình Nginx (`/usr/sbin/nginx`) |
| `-t` | Chế độ test: kiểm tra cú pháp, rồi thử mở các file được nhắc tới trong cấu hình. **Không** đụng tới Nginx đang chạy |

| Câu hỏi | Trả lời |
|---|---|
| Sao phải có `sudo`? | Lệnh phải mở cả các file của root, ví dụ `/run/nginx.pid`. Chạy không có sudo thì báo cú pháp ok nhưng vẫn ra "test failed" vì `Permission denied` |
| Sao phải chạy trước khi reload? | Nếu cấu hình lỗi: **reload** thì Nginx giữ cấu hình cũ, vẫn chạy, nhưng thay đổi của bạn không có tác dụng; **restart** thì Nginx tắt luôn, không lên lại. Chạy `-t` trước để thấy lỗi ngay, có chỉ ra file và số dòng |

---

## 5. `sudo systemctl reload nginx`

| Phần | Nghĩa |
|---|---|
| `systemctl` | Lệnh để điều khiển **systemd**, tiến trình số 1 có nhiệm vụ bật và quản lý các dịch vụ |
| `reload` | Bảo dịch vụ đọc lại cấu hình của nó. Nginx sẽ tạo worker mới theo cấu hình mới, còn worker cũ phục vụ xong khách đang có rồi mới tắt |
| `nginx` | Tên dịch vụ (`nginx.service`) |

Các lệnh `systemctl` khác:

| Lệnh | Nghĩa |
|---|---|
| `systemctl start nginx` | Bật dịch vụ |
| `systemctl stop nginx` | Tắt dịch vụ |
| `systemctl restart nginx` | Tắt rồi bật lại. Có một khoảng ngắn trang không chạy |
| `systemctl status nginx` | Xem đang chạy hay không, PID, các tiến trình, vài dòng log gần nhất |
| `systemctl is-active nginx` | Chỉ in `active` hoặc `inactive`/`failed` |
| `systemctl is-enabled nginx` | `enabled` nghĩa là dịch vụ tự bật khi máy khởi động |
| `systemctl cat nginx` | Xem file khai báo dịch vụ (unit file) |
| `systemctl show nginx -p Restart` | Xem một thuộc tính. `Restart=no` nghĩa là Nginx chết thì không tự bật lại |
| `systemctl daemon-reload` | Bảo **systemd** đọc lại các unit file. Khác với `reload` ở trên, vốn bảo **Nginx** đọc lại cấu hình của Nginx |

---

## 6. `sudo tail -n 3 /var/log/nginx/nginx-demo.access.log`

| Phần | Nghĩa |
|---|---|
| `tail` | In phần **cuối** của file |
| `-n 3` | In 3 dòng cuối. Không ghi `-n` thì mặc định là 10 dòng |
| `-f` (dùng thay cho `-n 3`) | In các dòng cuối rồi đứng chờ: file có dòng mới là in ra ngay. Thoát bằng Ctrl+C |
| `/var/log/` | Thư mục chứa log của Linux |
| `nginx/` | Thư mục log của Nginx |
| `nginx-demo.access.log` | File log riêng của trang demo |

Một dòng access log trên máy:

```text
127.0.0.1 - - [26/Nov/2026:10:49:03 +0700] "GET / HTTP/1.1" 200 989 "-" "curl/8.5.0"
```

| Phần | Nghĩa |
|---|---|
| `127.0.0.1` | Địa chỉ của người gọi |
| `-` (dấu thứ nhất) | Dấu gạch cố định, có sẵn trong định dạng log |
| `-` (dấu thứ hai) | Tên đăng nhập. Trang không yêu cầu đăng nhập nên để trống |
| `[26/Nov/2026:10:49:03 +0700]` | Thời gian, giờ Việt Nam (+7) |
| `"GET / HTTP/1.1"` | Yêu cầu: phương thức `GET`, đường dẫn `/`, giao thức HTTP/1.1 |
| `200` | Mã trạng thái trả về |
| `989` | Số byte nội dung đã gửi, không tính header. Đúng bằng kích thước `index.html` |
| `"-"` | Referer: trang trước đó dẫn tới đây. curl không gửi nên để trống |
| `"curl/8.5.0"` | User-Agent: chương trình nào đã gọi |

---

## 7. `access_log` và `error_log` (dòng trong file cấu hình Nginx)

| Dòng | Nghĩa |
|---|---|
| `access_log /var/log/nginx/nginx-demo.access.log;` | Mỗi request ghi **1 dòng** vào file này: ai gọi, gọi gì, mã trạng thái mấy |
| `error_log /var/log/nginx/nginx-demo.error.log;` | Ghi **lỗi và lý do lỗi** vào file này. Không ghi mức thì mặc định là mức `error` |
| `;` | Mỗi dòng cấu hình Nginx phải kết thúc bằng dấu chấm phẩy. Thiếu là `nginx -t` báo lỗi |

Ví dụ một dòng trong error log trên máy:

```text
[error] 168542#168542: *9 open() "/srv/nginx-demo/html/favicon.ico" failed (2: No such file or directory)
```

| Phần | Nghĩa |
|---|---|
| `[error]` | Mức độ của lỗi |
| `168542` | PID của worker đã xử lý request này |
| `open() "…favicon.ico" failed` | Nginx không mở được file. Chrome tự xin icon cho tab, nhưng trang demo không có file này |
| `No such file or directory` | Lý do: file không tồn tại, nên Nginx trả về 404 |

---

## 8. `/etc/nginx/conf.d/nginx-demo.conf`: vì sao đặt ở đây

| Phần đường dẫn | Nghĩa |
|---|---|
| `/etc` | Thư mục chứa **cấu hình** của cả máy |
| `/etc/nginx` | Thư mục cấu hình của Nginx |
| `conf.d` | **Thư mục** để thả thêm các file cấu hình phụ |
| `nginx-demo.conf` | **File** cấu hình của mình. Bắt buộc có đuôi `.conf` |

Lý do Nginx tự đọc file này: trong `/etc/nginx/nginx.conf` có sẵn dòng sau, nằm bên trong khối `http { }`:

```nginx
include /etc/nginx/conf.d/*.conf;
```

| Phần | Nghĩa |
|---|---|
| `include` | "Chép nội dung các file kia vào đúng chỗ này" |
| `*.conf` | Mọi file có đuôi `.conf`. Đặt tên `nginx-demo.txt` thì Nginx bỏ qua |
| Nằm trong `http { }` | Vì vậy file của mình chỉ cần chứa một khối `server { }` |

Lợi ích: không phải sửa file gốc của gói cài đặt. Muốn gỡ thì xóa đúng file này rồi reload.

Xem dòng đó trên máy: `grep -n include /etc/nginx/nginx.conf`

---

## 9. File `nginx-demo.conf`: từng dòng

| Dòng | Nghĩa |
|---|---|
| `server { … }` | Khai báo một trang web |
| `listen 127.0.0.1:8081;` | Nghe ở địa chỉ 127.0.0.1, cổng 8081, nên chỉ máy này vào được |
| `root /srv/nginx-demo/html;` | Thư mục chứa trang web. Nginx ghép `root` với đường dẫn để ra file. Ví dụ `/index.html` thành `/srv/nginx-demo/html/index.html` |
| `index index.html;` | Khi vào `/` thì trả về `index.html` |
| `location = /whoami { … }` | Quy tắc cho **đúng** đường dẫn `/whoami`. Dấu `=` là khớp chính xác |
| `default_type text/plain;` | Nội dung trả về là văn bản thường |
| `return 200 "$hostname\n";` | Trả ngay mã 200, nội dung là tên máy (`$hostname`) |

---

## 10. `M=$(cat /run/nginx.pid)` và `ps -o pid,ppid,user,cmd -p $M --ppid $M`

**Làm gì:** xem tiến trình master của Nginx và các worker con của nó.

| Phần | Nghĩa |
|---|---|
| `/run/nginx.pid` | File chứa PID (số định danh) của tiến trình master. `/run` là thư mục chứa thông tin tạm, mất khi tắt máy |
| `cat` | In nội dung file ra |
| `$( … )` | Chạy lệnh bên trong, lấy kết quả của nó |
| `M=` | Lưu kết quả đó vào biến tên `M` |
| `$M` | Lấy giá trị của biến `M` ra dùng |
| `ps` | Liệt kê tiến trình |
| `-o pid,ppid,user,cmd` | Chỉ in 4 cột này |
| `-p $M` | Lấy tiến trình có PID bằng `$M`, tức master |
| `--ppid $M` | Lấy thêm các tiến trình có **cha** là `$M`, tức các worker |

Kết quả trên máy:

```text
    PID    PPID USER     CMD
 145822       1 root     nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
 168540  145822 www-data nginx: worker process
 ...(4 worker)
```

| Cột | Nghĩa |
|---|---|
| `PID` | Số định danh của tiến trình |
| `PPID` | PID của tiến trình cha. Master có cha là `1`, tức systemd. Worker có cha là master |
| `USER` | Chạy bằng quyền của ai. Master chạy bằng `root` để mở cổng; worker chạy bằng `www-data`, quyền thấp nên an toàn hơn |
| `CMD` | Lệnh đã chạy. `daemon on` nghĩa là Nginx tự tách ra chạy nền |

---

## 11. `sudo kill -9 <PID>`

| Phần | Nghĩa |
|---|---|
| `kill` | Gửi **tín hiệu** tới một tiến trình |
| `-9` | Tín hiệu số 9, tên là KILL: giết ngay, tiến trình không chặn được |
| `<PID>` | PID của tiến trình muốn giết |

Các tín hiệu hay gặp:

| Số | Tên | Nghĩa chung | Với Nginx |
|---|---|---|---|
| 1 | HUP | Ban đầu là "mất terminal" | **Nạp lại cấu hình** |
| 3 | QUIT | Thoát | **Tắt êm**: phục vụ xong khách rồi mới tắt |
| 9 | KILL | Giết ngay | Không chặn được |
| 15 | TERM | Yêu cầu kết thúc | **Tắt nhanh** |

Thử: giết một **worker** thì master tạo ngay worker mới. Nhưng nếu cả Nginx chết thì nằm im, vì systemd đang để `Restart=no`.

---

## 12. `ls -l` và chuỗi quyền

```text
-rw-r--r-- 1 root root 989 ... index.html
```

| Phần | Nghĩa |
|---|---|
| `-` (ký tự đầu) | Loại: `-` là file thường, `d` là thư mục, `l` là symlink (lối tắt) |
| `rw-` | Quyền của **chủ file**: đọc (`r`), ghi (`w`), không được chạy |
| `r--` | Quyền của **nhóm**: chỉ đọc |
| `r--` | Quyền của **người khác**: chỉ đọc. Nhờ vậy worker `www-data` đọc được trang |
| `root root` | Chủ file là `root`, nhóm là `root` |
| `989` | Kích thước, tính bằng byte |

---

## 13. Các lệnh cài đặt trong bài

| Lệnh | Từng phần |
|---|---|
| `sudo apt update` | `apt`: trình quản lý gói của Ubuntu/Mint. `update`: tải lại danh sách gói mới nhất |
| `sudo apt install -y nginx` | `install`: cài gói. `-y`: tự trả lời "yes", không hỏi lại |
| `sudo mkdir -p /srv/nginx-demo/html` | `mkdir`: tạo thư mục. `-p`: tạo luôn các thư mục cha nếu chưa có, đã có rồi thì không báo lỗi |
| `sudo cp site/index.html /srv/nginx-demo/html/` | `cp`: chép file. Cú pháp: `cp <nguồn> <đích>` |
| `grep worker_processes /etc/nginx/nginx.conf` | Tìm dòng có chữ `worker_processes`. Kết quả `auto` nghĩa là số worker bằng số nhân CPU |
| `nproc` | In số nhân CPU. Máy này có 4, nên có 4 worker |

---

## 14. Thư mục Linux hay gặp

| Thư mục | Chứa gì | Trong bài |
|---|---|---|
| `/etc` | Cấu hình | `/etc/nginx/` |
| `/srv` | Dữ liệu máy phục vụ ra ngoài | `/srv/nginx-demo/html/` (trang web) |
| `/var/log` | Log | `/var/log/nginx/` |
| `/run` | Thông tin tạm, mất khi tắt máy | `/run/nginx.pid` |
| `/usr/sbin` | Chương trình dành cho quản trị | `/usr/sbin/nginx` |
| `/dev/null` | "Thùng rác": ghi gì vào cũng mất | Dùng trong lệnh `curl -o /dev/null` |

---

# Phần 2. Nginx chạy trên Linux thế nào

---

## 15. Từ lúc bật máy tới lúc Nginx trả trang

| Bước | Chuyện gì xảy ra | Lệnh để xem | Kết quả trên máy |
|---|---|---|---|
| 1 | Bật máy, bootloader nạp **kernel**: lõi của Linux, làm việc trực tiếp với phần cứng | `uname -r` | `7.0.0-34-generic` |
| 2 | Kernel chạy tiến trình đầu tiên, PID 1, là **systemd** | `ps -o pid,cmd -p 1` | `1 /sbin/init splash`. `/sbin/init` là lối tắt tới systemd |
| 3 | systemd bật các dịch vụ đã `enable`, trong đó có Nginx | `systemctl is-enabled nginx` | `enabled` |
| 4 | systemd chạy các lệnh ghi trong file dịch vụ của Nginx | `systemctl cat nginx` | Mục 17 |
| 5 | Master (root) đọc cấu hình, mở cổng 8081, tạo 4 worker (www-data) | `ps -o pid,ppid,user,cmd -p $M --ppid $M` | Mục 10 |
| 6 | Worker nhận request, đọc file trong `/srv/nginx-demo/html`, trả trang | `curl http://127.0.0.1:8081/` | Mục 1 |

Tách các lệnh mới:

| Lệnh | Từng phần |
|---|---|
| `uname -r` | `uname`: thông tin hệ thống. `-r`: chỉ in phiên bản kernel |
| `ps -o pid,cmd -p 1` | `-o pid,cmd`: chỉ in cột PID và lệnh. `-p 1`: chỉ lấy tiến trình số 1 |
| `systemctl is-enabled nginx` | Hỏi: Nginx có được đặt tự bật khi khởi động không |

---

## 16. `enable` khác `start`

| Lệnh | Nghĩa |
|---|---|
| `sudo systemctl start nginx` | Bật **ngay bây giờ**. Chưa `enable` thì khởi động lại máy là không tự bật |
| `sudo systemctl enable nginx` | Đặt **tự bật mỗi khi khởi động máy**. Không bật ngay |
| `sudo systemctl enable --now nginx` | `--now`: làm cả hai |
| `sudo systemctl disable nginx` | Bỏ tự bật khi khởi động |

`enable` thật ra chỉ tạo một symlink. Xem bằng `ls -l /etc/systemd/system/multi-user.target.wants/nginx.service`:

```text
lrwxrwxrwx 1 root root 37 Nov 26 10:05 /etc/systemd/system/multi-user.target.wants/nginx.service -> /usr/lib/systemd/system/nginx.service
```

| Phần | Nghĩa |
|---|---|
| `multi-user.target.wants/` | Thư mục "khi khởi động thì bật những gì". Mỗi lối tắt trong này là một dịch vụ tự bật |
| `-> /usr/lib/systemd/system/nginx.service` | Trỏ tới file dịch vụ thật của Nginx |
| `Nov 26 10:05` | Tạo lúc cài Nginx: gói apt cài xong tự `enable` |

---

## 17. File dịch vụ: `systemctl cat nginx`

| Phần | Nghĩa |
|---|---|
| `cat` | In nội dung file dịch vụ (unit file) |
| `nginx` | Của dịch vụ nào |

File nằm ở `/usr/lib/systemd/system/nginx.service`, do gói cài. Không sửa thẳng file này vì cập nhật gói sẽ ghi đè. Muốn sửa thì dùng `sudo systemctl edit nginx`.

Các dòng quan trọng:

| Dòng | Nghĩa |
|---|---|
| `Type=forking` | Nginx tự tách ra chạy nền rồi lệnh gốc thoát. systemd biết trước và chờ đúng kiểu đó |
| `PIDFile=/run/nginx.pid` | systemd đọc file này để biết PID của master |
| `ExecStartPre=/usr/sbin/nginx -t -q -g 'daemon on; master_process on;'` | Trước khi bật: chạy `nginx -t` kiểm tra cấu hình (`-q`: chỉ in khi có lỗi). Sai là không bật |
| `ExecStart=/usr/sbin/nginx -g 'daemon on; master_process on;'` | Lệnh bật |
| `ExecReload=… -s reload` | `systemctl reload` chạy lệnh này: gửi tín hiệu HUP cho master |
| `ExecStop=… --retry QUIT/5 …` | `systemctl stop` chạy lệnh này: gửi QUIT (tắt êm), chờ 5 giây. Chưa tắt thì systemd gửi TERM, rồi KILL |
| `WantedBy=multi-user.target` | `enable` dựa vào dòng này để tạo symlink (mục 16) |
| Không có dòng `Restart=` | Nên mặc định là `Restart=no`: Nginx chết thì nằm im |

Tách lệnh `ExecStart`:

| Phần | Nghĩa |
|---|---|
| `/usr/sbin/nginx` | Chương trình Nginx |
| `-g '…'` | Thêm chỉ thị cấu hình ngay trên dòng lệnh, như thể ghi trong `nginx.conf` |
| `daemon on;` | Tự tách ra **chạy nền** |
| `master_process on;` | Chạy kiểu 1 master + nhiều worker |

---

## 18. Đọc `systemctl status nginx`

```text
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Thu 2026-11-26 10:05:31 +07; 5h 36min ago
   Main PID: 145822 (nginx)
      Tasks: 5 (limit: 21083)
     Memory: 4.0M (peak: 8.3M)
        CPU: 168ms
     CGroup: /system.slice/nginx.service
             ├─145822 "nginx: master process /usr/sbin/nginx -g daemon on; master_process on;"
             ├─168540 "nginx: worker process"
             ...
```

| Phần | Nghĩa |
|---|---|
| `●` | Chấm trạng thái: xanh là đang chạy, đỏ là lỗi |
| `Loaded: loaded (…)` | systemd đã đọc được file dịch vụ ở đường dẫn này |
| `enabled` | Tự bật khi khởi động máy |
| `Active: active (running)` | Đang chạy. Trạng thái khác: `inactive (dead)` là đã tắt, `failed` là chết vì lỗi |
| `since … 10:05:31` | Bật từ lúc nào. `reload` không đổi mốc này, `restart` thì có |
| `Main PID: 145822` | PID của master |
| `Tasks: 5` | 5 tiến trình: 1 master + 4 worker |
| `Memory: 4.0M` | RAM cả Nginx đang dùng |
| `CPU: 168ms` | Tổng thời gian CPU đã dùng từ lúc bật |
| `CGroup: /system.slice/nginx.service` | Nhóm chứa mọi tiến trình của Nginx. systemd dùng nhóm này để đếm RAM, CPU và tắt được hết khi `stop` |
| Các dòng `├─…` | Từng tiến trình trong nhóm |

Bên dưới còn vài dòng log cuối, lấy từ `journalctl`.

---

## 19. `journalctl -u nginx -n 5 --no-pager`

| Phần | Nghĩa |
|---|---|
| `journalctl` | Đọc nhật ký do systemd thu thập |
| `-u nginx` | Chỉ lấy dòng của dịch vụ Nginx |
| `-n 5` | 5 dòng cuối |
| `--no-pager` | In thẳng ra, không mở trình xem từng trang |

```text
Nov 26 10:17:03 thanhle systemd[1]: Reloading nginx.service - A high performance web server and a reverse proxy server...
Nov 26 10:17:03 thanhle nginx[168535]: 2026/11/26 10:17:03 [notice] 168535#168535: signal process started
Nov 26 10:17:03 thanhle systemd[1]: Reloaded nginx.service - A high performance web server and a reverse proxy server.
```

| Phần | Nghĩa |
|---|---|
| `Nov 26 10:17:03` | Thời gian |
| `thanhle` | Tên máy |
| `systemd[1]` | Dòng do systemd ghi. Số trong ngoặc là PID |
| `nginx[168535]` | Dòng do lệnh `nginx -s reload` ghi: nó gửi tín hiệu cho master rồi thoát |
| `Reloading…` rồi `Reloaded…` | Bắt đầu reload, rồi reload xong |

Ba nơi xem log, mỗi nơi trả lời một câu hỏi:

| Câu hỏi | Xem ở đâu |
|---|---|
| Nginx có bật được không, vì sao không bật | `systemctl status nginx`, `journalctl -u nginx` |
| Ai gọi trang nào, mã trạng thái mấy | access log (mục 6) |
| Request bị lỗi vì sao | error log (mục 7) |

---

## 20. Reload: master giữ nguyên, chỉ thay worker

### `ps -o pid,ppid,user,start,cmd -p $M --ppid $M`

Giống mục 10, thêm cột `start` (giờ tiến trình được tạo). Trước đó chạy `M=$(cat /run/nginx.pid)`.

```text
    PID    PPID USER      STARTED CMD
 145822       1 root     10:05:31 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
 168540  145822 www-data 10:17:03 nginx: worker process
 168541  145822 www-data 10:17:03 nginx: worker process
 168542  145822 www-data 10:17:03 nginx: worker process
 168543  145822 www-data 10:17:03 nginx: worker process
```

| Thấy gì | Nghĩa |
|---|---|
| Master tạo lúc `10:05:31` | Đúng mốc `since` trong `systemctl status` (mục 18) |
| Worker tạo lúc `10:17:03` | Đúng lần reload cuối trong journal (mục 19) |
| Kết luận | `reload` giữ nguyên master, chỉ thay worker, nên trang không bị gián đoạn. `restart` thì master cũng bị thay |

| Lệnh | Trang có bị gián đoạn? |
|---|---|
| `sudo systemctl reload nginx` | Không |
| `sudo systemctl restart nginx` | Có, một khoảng ngắn |
| `sudo kill -9 <PID master>` | Có, và không tự bật lại vì `Restart=no`. `systemctl status` sẽ báo `failed` |

---

## 21. Vì sao master là root, worker là `www-data`

| Ai | Chạy bằng | Lý do |
|---|---|---|
| master | root | Cần mở cổng **dưới 1024** (Nginx mặc định nghe cổng 80), và mở các file chỉ root mở được như `/run/nginx.pid` |
| worker | `www-data` | Worker nhận request từ bên ngoài. Lỡ bị tấn công thì kẻ tấn công chỉ có quyền của `www-data`, không có root |

Dòng ra lệnh dùng `www-data` là dòng 1 của `/etc/nginx/nginx.conf`: `user www-data;`.

Thử trên máy bằng web server có sẵn của Python:

| Lệnh | Kết quả | Nghĩa |
|---|---|---|
| `python3 -m http.server 81 --bind 127.0.0.1` | `PermissionError: [Errno 13] Permission denied` | User thường không được mở cổng dưới 1024 |
| `python3 -m http.server 8081 --bind 127.0.0.1` | `OSError: [Errno 98] Address already in use` | Cổng 8081 đã có Nginx giữ. Mỗi cặp IP:cổng chỉ một chương trình được nghe |

| Phần | Nghĩa |
|---|---|
| `python3` | Chạy Python |
| `-m http.server` | Chạy web server đơn giản có sẵn trong Python |
| `81` / `8081` | Cổng muốn nghe |
| `--bind 127.0.0.1` | Địa chỉ muốn nghe |

---

# Phần 3. Linux và Docker

Trên máy đang chạy cùng lúc hai Nginx:

| | Cài bằng apt | Trong Docker |
|---|---|---|
| Ở đâu | Thẳng trên Linux | Container `nginx-demo-nginx-1` |
| Cổng | `127.0.0.1:8081` | `127.0.0.1:8082` |

Dùng các lệnh Linux để soi cả hai.

---

## 22. Container cũng chỉ là tiến trình của máy

### `ps aux | grep nginx` (chạy trên máy)

```text
root      145822 ... nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
root      176646 ... nginx: master process nginx -g daemon off;
```

| Dòng | Nghĩa |
|---|---|
| `145822 … daemon on` | Nginx cài bằng apt |
| `176646 … daemon off` | Nginx **trong container**. Đứng ở máy vẫn thấy nó như một tiến trình bình thường |

### `docker top nginx-demo-nginx-1`

| Phần | Nghĩa |
|---|---|
| `docker top` | Xem tiến trình trong container, số PID tính theo **máy** |
| `nginx-demo-nginx-1` | Tên container |

```text
UID         PID      PPID     ...  CMD
root        176646   176621   ...  nginx: master process nginx -g daemon off;
message+    176717   176646   ...  nginx: worker process
...
```

### `docker exec nginx-demo-nginx-1 ps`

| Phần | Nghĩa |
|---|---|
| `docker exec` | Chạy một lệnh **bên trong** container đang chạy |
| `nginx-demo-nginx-1` | Container nào |
| `ps` | Lệnh chạy bên trong |

```text
PID   USER     TIME  COMMAND
    1 root      0:00 nginx: master process nginx -g daemon off;
   29 nginx     0:00 nginx: worker process
   30 nginx     0:00 nginx: worker process
   31 nginx     0:00 nginx: worker process
   32 nginx     0:00 nginx: worker process
  184 root      0:00 ps
```

| | Nhìn từ máy | Nhìn từ trong container |
|---|---|---|
| PID master | `176646` | `1` |
| Thấy những tiến trình nào | Mọi tiến trình của máy | Chỉ Nginx và lệnh `ps` vừa chạy |
| Tên user worker | `message+` | `nginx` |

| Điều thấy được | Giải thích |
|---|---|
| Cùng một tiến trình mà có hai số PID | Container có **bộ đếm PID riêng**. Bên trong, Nginx là tiến trình số 1 |
| Bên trong chỉ thấy tiến trình của mình | Container bị "che mắt", không thấy phần còn lại của máy |
| Tên user khác nhau | Kernel chỉ lưu **số** user là 101. Trong container số 101 tên là `nginx`; trên máy số 101 tên là `messagebus` (`ps` cắt thành `message+`) |
| Master trong container là `root` | Là root thật của máy. Docker mặc định không đổi số user |

---

## 23. Chung kernel, khác hệ điều hành

Mỗi lệnh chạy hai lần: một lần trên máy, một lần trong container bằng `docker exec nginx-demo-nginx-1 <lệnh>`.

| Lệnh | Trên máy | Trong container |
|---|---|---|
| `uname -r` | `7.0.0-34-generic` | `7.0.0-34-generic` |
| `head -2 /etc/os-release` | `Linux Mint 22.3 (Zena)` | `Alpine Linux` |
| `nginx -v` | `nginx/1.24.0 (Ubuntu)` | `nginx/1.29.8` |
| `hostname` | `thanhle` | `2a31510279cb` |

| Phần | Nghĩa |
|---|---|
| `/etc/os-release` | File ghi tên hệ điều hành. `head -2`: 2 dòng đầu |
| `hostname` | In tên máy |

| Điều thấy được | Nghĩa |
|---|---|
| `uname -r` giống hệt | Container **không có kernel riêng**, dùng chung kernel của máy. Đây là điểm khác với máy ảo (VM): máy ảo có kernel riêng |
| `os-release` khác | Container mang theo **file** của một hệ điều hành khác (Alpine), không mang kernel |
| `nginx -v` khác | Hai phiên bản Nginx chạy cạnh nhau trên cùng một máy |
| `hostname` khác | Container có tên máy riêng, bằng ID container. Vì vậy `curl http://127.0.0.1:8081/whoami` in `thanhle`, còn `curl http://127.0.0.1:8082/whoami` in `2a31510279cb` |

---

## 24. Vì sao trong Docker phải `daemon off`

| | systemd (Linux) | Docker |
|---|---|---|
| Trông tiến trình nào | Tiến trình có PID ghi trong `/run/nginx.pid` | Tiến trình chính của container (PID 1 bên trong) |
| Nginx phải chạy kiểu | `daemon on`: tách ra chạy nền, lệnh gốc thoát | `daemon off`: đứng yên làm tiến trình chính |
| Nếu tiến trình chính thoát | Không sao, systemd đã biết PID master qua file | Docker hiểu là xong việc, **container dừng** |

Cùng một Nginx, cùng một tùy chọn `daemon`, nhưng người trông khác nhau nên phải bật khác nhau.

---

## 25. Log trong Docker: `docker logs`

### `docker logs --tail 2 nginx-demo-nginx-1`

| Phần | Nghĩa |
|---|---|
| `docker logs` | Xem những gì container in ra màn hình |
| `--tail 2` | 2 dòng cuối (giống `tail -n 2`). Thêm `-f` để đứng chờ dòng mới |
| `nginx-demo-nginx-1` | Container nào |

```text
172.30.0.1 - - [26/Nov/2026:03:51:31 +0000] "GET /whoami HTTP/1.1" 200 13 "-" "curl/8.5.0" "-"
172.30.0.1 - - [26/Nov/2026:08:42:15 +0000] "GET /whoami HTTP/1.1" 200 13 "-" "curl/8.5.0" "-"
```

| Phần | Nghĩa |
|---|---|
| `172.30.0.1` | Người gọi, nhìn từ trong container: là địa chỉ mạng ảo Docker tạo ra, vì request từ máy đi vào container qua mạng ảo đó |
| `+0000` | Giờ quốc tế (UTC): container không đặt múi giờ Việt Nam. `03:51 +0000` là `10:51` giờ VN |
| `13` | 13 byte: `2a31510279cb` (12 ký tự) + xuống dòng |
| `"-"` cuối | Ô thêm trong định dạng log của image chính thức. Trống |

Vì sao log không nằm trong `/var/log/nginx` của máy: trong image, `/var/log/nginx/access.log` là lối tắt tới `/dev/stdout`, tức "màn hình" của tiến trình. Docker hứng màn hình đó, nên phải xem bằng `docker logs`.

---

## 26. Docker tách container bằng gì

Docker không phát minh ra cách tách. Nó dùng các tính năng **có sẵn trong kernel Linux**:

| Tính năng của kernel | Làm gì | Thấy ở đâu trong bài |
|---|---|---|
| namespace PID | Bộ đếm PID riêng | PID 1 bên trong, 176646 bên ngoài (mục 22) |
| namespace mạng | Card mạng, IP, cổng riêng | Container nghe cổng 80 của riêng nó. Máy cũng có Nginx nghe cổng 80, nhưng không đụng nhau. Ra ngoài qua `127.0.0.1:8082 → 80` |
| namespace thư mục | Cây thư mục riêng | Bên trong là Alpine, bên ngoài là Mint (mục 23) |
| namespace tên máy | Hostname riêng | `2a31510279cb` (mục 23) |
| cgroup | Gom tiến trình thành nhóm để đếm và giới hạn CPU, RAM | systemd cũng dùng cgroup cho Nginx: dòng `CGroup:` ở mục 18 |

Container = **tiến trình Linux bình thường** + namespace (để tách) + cgroup (để đếm, giới hạn) + image (để mang theo file).

---

## 27. Bảng so sánh

| | Nginx cài bằng apt | Nginx trong Docker | Mục |
|---|---|---|---|
| Ai bật, ai trông | systemd | Docker | 32, 41 |
| `daemon` | `on` | `off` | 34, 41 |
| PID master | `145822` | `176646` ngoài máy, `1` trong container | 39 |
| User master / worker | root / `www-data` | root / `nginx` | 38, 39 |
| Kernel | `7.0.0-34-generic` | Giống hệt | 40 |
| Hệ điều hành bên trên | Linux Mint 22.3 | Alpine | 40 |
| Phiên bản Nginx | 1.24.0 | 1.29.8 | 40 |
| Cấu hình | `/etc/nginx/conf.d/nginx-demo.conf` trên máy | Nằm trong image, chép vào lúc build (`COPY` trong Dockerfile) | 25 |
| Trang web | `/srv/nginx-demo/html` trên máy | `/usr/share/nginx/html` trong image | 26 |
| Log | File trong `/var/log/nginx` | `docker logs` | 23, 42 |
| Giờ trong log | `+0700` | `+0000` | 23, 42 |
| Tự bật lại khi chết | Không | Không (compose chưa có dòng `restart:`) | 34, 46 |

---

## 28. Chạy thẳng trên Linux có vấn đề gì, Docker giải quyết thế nào

| Vấn đề khi chạy thẳng trên Linux | Thấy trên máy | Docker làm gì |
|---|---|---|
| Cả máy chỉ cài được **một** bản Nginx, là bản kho apt đang có | `apt list -a nginx` (`-a`: mọi bản có trong kho): chỉ có Nginx 1.24.0 | Mỗi image một phiên bản. 1.24 và 1.29 đang chạy cạnh nhau (mục 23) |
| Phần mềm gắn với hệ điều hành của máy | Bản `1.24.0-2ubuntu7.21` là bản đóng gói cho Ubuntu | Image mang theo hệ điều hành của nó, máy nào có Docker cũng chạy giống nhau |
| File rải nhiều nơi, khó chép sang máy khác, khó dọn sạch | Cấu hình ở `/etc`, chương trình ở `/usr`, log ở `/var/log`, trang ở `/srv`; `apt remove` vẫn để lại cấu hình | Mọi thứ nằm trong image. Xóa container và image là sạch |
| Cài và cấu hình bằng tay, máy mới phải làm lại từng bước | `apt install`, `mkdir`, `cp`, sửa file, reload (mục 13) | Viết một lần trong `Dockerfile` và `compose.yaml`, máy khác chỉ cần `docker compose up` |
| Cổng dùng chung cả máy, hai chương trình dễ giẫm chân nhau | `Address already in use` (mục 21) | Mỗi container có mạng riêng, đều nghe cổng 80 bên trong. Chỉ cổng mở ra máy (8082, 8083…) phải khác nhau |

---

## 29. Docker không tự giải quyết gì, và cái giá phải trả

| Điều | Thấy trên máy | Ghi chú |
|---|---|---|
| Không tự bật lại khi chết | `02-docker/compose.yaml` không có dòng `restart:` | Phải tự thêm. Trên Linux cũng làm được: thêm `Restart=on-failure` bằng `sudo systemctl edit nginx` |
| Không tự giới hạn RAM, CPU | Compose không khai giới hạn | Docker và systemd đều giới hạn được, và đều dùng cgroup bên dưới |
| Chung kernel | `uname -r` giống nhau (mục 23) | Kernel có lỗi thì mọi container cùng chịu. Cần kernel riêng thì phải dùng máy ảo |
| Root trong container là root của máy | Master trong container là `root` (mục 22) | Nếu thoát được ra khỏi container là có quyền root trên máy |
| Nhóm `docker` gần như bằng root | `id` có `986(docker)` (mục 40) | Ai dùng được `docker` thì gần như có quyền root trên máy |
| Thêm một lớp phải học khi gỡ lỗi | Log ở `docker logs`, giờ UTC, mạng ảo `docker0`, `br-…`, `veth…` (mục 44, 25) | Lỗi có thể nằm ở Nginx, ở Docker, hoặc ở mạng giữa hai bên |
| Dữ liệu ghi bên trong container mất khi xóa container | | Phải dùng volume để giữ lại |
| Tốn ổ đĩa | `docker images nginx-demo`: `92.6MB` | Một trang 989 byte nhưng image nặng 92.6MB, vì mang theo cả Alpine và Nginx |

Kết luận: Docker **không thay** Linux. Docker dùng chính tính năng của kernel Linux để đóng gói và tách chương trình. Hiểu Linux (tiến trình, user, quyền, cổng, log, systemd) thì mới gỡ lỗi được container.

---

## 30. Tự kiểm tra

| Câu hỏi | Trả lời ngắn | Mục |
|---|---|---|
| Bật máy lên, ai bật Nginx? | systemd (PID 1), vì Nginx đã được `enable` | 15, 16 |
| `enable` khác `start` thế nào? | `enable`: tự bật khi khởi động. `start`: bật ngay | 16 |
| `reload` khác `restart` thế nào? | `reload` giữ master, thay worker, không gián đoạn. `restart` tắt hết rồi bật lại | 20 |
| Vì sao phải `nginx -t` trước khi reload? | Thấy lỗi trước. Dùng `sudo nginx -t && sudo systemctl reload nginx` | 4, 47 |
| Vì sao master là root, worker là `www-data`? | Master cần mở cổng dưới 1024 và file của root. Worker nhận request từ ngoài nên chạy quyền thấp | 21 |
| Trang báo 403, kiểm tra gì? | Error log có `Permission denied` không. Thử `sudo -u www-data cat <file>` | 7, 41 |
| Không vào được trang (`000`), kiểm tra theo thứ tự nào? | `systemctl status nginx` → `ss -ltn \| grep 8081` → `journalctl -u nginx` → error log | 18, 3, 19, 7 |
| Nginx chết có tự bật lại không? | Không, vì `Restart=no`. Container hiện tại cũng không | 17, 29 |
| Container có phải máy ảo không? | Không. Là tiến trình Linux trên máy, chung kernel, được tách bằng namespace và đếm bằng cgroup | 22, 23, 26 |
| Vì sao trong Docker phải `daemon off`? | Docker trông tiến trình chính. Nginx tách ra nền thì tiến trình chính thoát, container dừng | 24 |
| Docker giải quyết gì, tốn gì? | Xem hai bảng | 28, 29 |

---

# Phần 4. Kiến thức nền: Linux cơ bản (đọc sau)

Học theo thứ tự từ trên xuống. Mỗi mục là một nhóm lệnh dùng hằng ngày. Gặp lệnh lạ ở các phần trên thì tra ở đây.

---

## 31. Terminal, shell và cấu trúc một lệnh

| Từ | Nghĩa |
|---|---|
| Terminal | Cửa sổ để gõ lệnh |
| Shell | Chương trình đọc lệnh bạn gõ rồi chạy. Máy này dùng `bash` (`echo $SHELL` in ra `/bin/bash`) |
| Dấu nhắc `thanhle@thanhle:~$` | `thanhle` (user) `@` `thanhle` (tên máy) `:` `~` (đang đứng ở thư mục nhà) `$` (user thường; là root thì hiện `#`) |

Một lệnh gồm 3 phần. Ví dụ `ls -l /etc/nginx`:

| Phần | Gọi là | Nghĩa |
|---|---|---|
| `ls` | Lệnh | Tên chương trình cần chạy |
| `-l` | Tùy chọn | Đổi cách lệnh chạy. Thường bắt đầu bằng dấu `-` |
| `/etc/nginx` | Tham số | Lệnh làm việc với cái gì |

Quy tắc viết tùy chọn:

| Kiểu | Ví dụ | Nghĩa |
|---|---|---|
| Ngắn: 1 gạch + 1 chữ | `-a` | |
| Dài: 2 gạch + cả chữ | `--all` | Cùng nghĩa với `-a`, dễ đọc hơn |
| Gộp nhiều tùy chọn ngắn | `ls -la`, `ss -ltn` | `-la` = `-l -a`. `-ltn` = `-l -t -n` |
| Tùy chọn có giá trị đi kèm | `tail -n 3`, `curl -o /dev/null` | Giá trị viết ngay sau tùy chọn |
| Phân biệt chữ hoa, chữ thường | `-v` khác `-V`, `File.txt` khác `file.txt` | Linux coi là hai thứ khác nhau |

Phím tắt nên nhớ:

| Phím | Làm gì |
|---|---|
| `Tab` | Tự điền nốt tên lệnh, tên file. Bấm 2 lần để xem các gợi ý |
| `↑` `↓` | Gọi lại các lệnh đã gõ |
| `Ctrl+C` | Dừng lệnh đang chạy (ví dụ thoát `tail -f`, `ping`) |
| `Ctrl+L` | Xóa màn hình |
| `Ctrl+R` | Gõ vài chữ để tìm lại lệnh cũ |
| `history` | In danh sách lệnh đã gõ |

---

## 32. Tự tra cứu: `man` và `--help`

### `man ls`

| Phần | Nghĩa |
|---|---|
| `man` | Mở sách hướng dẫn (manual) của một lệnh |
| `ls` | Lệnh cần xem |

| Phím trong `man` | Làm gì |
|---|---|
| `Space` | Trang sau |
| `b` | Trang trước |
| `/chữ` rồi `Enter` | Tìm chữ đó. `n` để tới kết quả tiếp theo |
| `q` | Thoát |

### `ls --help`

| Phần | Nghĩa |
|---|---|
| `--help` | In hướng dẫn ngắn thẳng ra màn hình. Hầu hết lệnh đều có |

Dài quá thì nối với `less` để xem từng trang: `ls --help | less` (`|` xem mục 47).

---

## 33. Cây thư mục Linux

Linux chỉ có **một cây** thư mục, gốc là `/`. Không có ổ C, ổ D như Windows; ổ đĩa khác được "gắn" vào một thư mục trong cây.

| Thư mục | Chứa gì | Ví dụ trong bài |
|---|---|---|
| `/` | Gốc của mọi thứ | |
| `/home/thanhle` | Thư mục nhà của user `thanhle`. Viết tắt là `~` | |
| `/root` | Thư mục nhà của root | |
| `/etc` | **Cấu hình** của cả máy | `/etc/nginx/` |
| `/var/log` | **Log** | `/var/log/nginx/` |
| `/var/lib` | Dữ liệu chương trình tự lưu | Docker lưu image ở `/var/lib/docker` |
| `/tmp` | File tạm, bị dọn khi khởi động lại máy | |
| `/usr/bin` | Lệnh cho mọi người dùng | `ls`, `curl` |
| `/usr/sbin` | Lệnh dành cho quản trị | `/usr/sbin/nginx` |
| `/srv` | Dữ liệu máy phục vụ ra ngoài | `/srv/nginx-demo/html/` |
| `/run` | Thông tin lúc đang chạy, mất khi tắt máy | `/run/nginx.pid` |
| `/dev` | Thiết bị, hiện ra dưới dạng file | `/dev/null`, `/dev/sda` (ổ cứng) |
| `/proc` | Thông tin tiến trình, do kernel tạo ra | |
| `/mnt` | Chỗ gắn ổ đĩa khác | Bài lab nằm ở `/mnt/data/nginx` |

---

## 34. Đứng ở đâu, đi đâu: `pwd` và `cd`

### `pwd`

| Phần | Nghĩa |
|---|---|
| `pwd` | In thư mục đang đứng (print working directory) |

Kết quả: `/mnt/data/nginx`

### `cd`

| Lệnh | Nghĩa |
|---|---|
| `cd /etc/nginx` | Đi tới `/etc/nginx`. Đường dẫn **tuyệt đối**: bắt đầu bằng `/`, tính từ gốc |
| `cd conf.d` | Đi vào `conf.d` nằm trong chỗ đang đứng. Đường dẫn **tương đối** |
| `cd ..` | Lên thư mục cha |
| `cd ~` hoặc `cd` | Về thư mục nhà |
| `cd -` | Quay lại thư mục vừa đứng trước đó |

| Ký hiệu | Nghĩa |
|---|---|
| `/` ở đầu | Gốc |
| `.` | Thư mục đang đứng |
| `..` | Thư mục cha |
| `~` | Thư mục nhà |

---

## 35. Xem trong thư mục có gì: `ls`

### `ls -la /srv/nginx-demo/html`

| Phần | Nghĩa |
|---|---|
| `ls` | Liệt kê file và thư mục |
| `-l` | Dạng dài: quyền, chủ, kích thước, ngày |
| `-a` | Hiện cả file **ẩn**. File ẩn là file có tên bắt đầu bằng dấu `.` |
| `/srv/nginx-demo/html` | Thư mục cần xem. Bỏ trống thì xem chỗ đang đứng |

```text
total 12
drwxr-xr-x 2 root root 4096 Nov 26 10:16 .
drwxr-xr-x 3 root root 4096 Nov 26 10:16 ..
-rw-r--r-- 1 root root  989 Nov 26 10:16 index.html
```

| Cột | Nghĩa |
|---|---|
| `drwxr-xr-x` | Loại và quyền (mục 41) |
| `2`, `3`, `1` | Số liên kết tới mục này. Mới học thì bỏ qua |
| `root root` | Chủ và nhóm |
| `989` | Kích thước, đơn vị byte |
| `Nov 26 10:16` | Lần sửa cuối |
| `.` và `..` | Chính thư mục này và thư mục cha |

Tùy chọn khác hay dùng:

| Tùy chọn | Nghĩa | Ví dụ |
|---|---|---|
| `-h` | Kích thước dễ đọc (K, M, G). Đi cùng `-l` | `ls -lh /var/log/nginx` in `total 16K` |
| `-t` | Sắp theo thời gian sửa, mới nhất lên đầu | `ls -lt /var/log/nginx` |
| `-r` | Đảo thứ tự | `ls -ltr`: mới nhất xuống cuối |

---

## 36. Xem nội dung file

| Lệnh | Từng phần | Dùng khi |
|---|---|---|
| `cat /etc/nginx/conf.d/nginx-demo.conf` | `cat`: in **toàn bộ** file ra màn hình | File ngắn |
| `less /etc/nginx/nginx.conf` | `less`: xem từng trang, cuộn lên xuống được | File dài |
| `head -n 3 /etc/nginx/nginx.conf` | `head`: in phần **đầu**. `-n 3`: 3 dòng | Xem nhanh đầu file |
| `tail -n 3 <file>` | `tail`: in phần **cuối** | Xem log mới nhất (mục 6) |
| `tail -f <file>` | `-f`: đứng chờ, có dòng mới là in ra | Theo dõi log trực tiếp |
| `wc -l <file>` | `wc`: đếm. `-l`: đếm số dòng | Biết file dài bao nhiêu |

Kết quả `head -n 3 /etc/nginx/nginx.conf`:

```text
user www-data;
worker_processes auto;
pid /run/nginx.pid;
```

Phím trong `less` giống `man`: `Space` trang sau, `b` trang trước, `/chữ` tìm, `G` xuống cuối, `g` lên đầu, `q` thoát.

---

## 37. Tạo, chép, đổi tên, xóa

| Lệnh | Từng phần | Nghĩa |
|---|---|---|
| `mkdir -p a/b/c` | `mkdir`: tạo thư mục. `-p`: tạo luôn các thư mục cha, đã có thì không báo lỗi | Tạo `a`, trong có `b`, trong có `c` |
| `touch ghichu.txt` | `touch`: tạo file rỗng. File đã có thì chỉ cập nhật giờ sửa | |
| `cp ghichu.txt ban-sao.txt` | `cp <nguồn> <đích>`: chép | Chép ra file mới |
| `cp -r thu-muc thu-muc-moi` | `-r`: chép cả thư mục và mọi thứ bên trong | |
| `mv ban-sao.txt doi-ten.txt` | `mv <cũ> <mới>`: đổi tên | |
| `mv file /tmp/` | `mv` sang thư mục khác là **chuyển chỗ** | |
| `ln -s ghichu.txt loi-tat` | `ln`: tạo liên kết. `-s`: dạng symlink (lối tắt). Thứ tự: `ln -s <file thật> <tên lối tắt>` | |
| `rm doi-ten.txt` | `rm`: xóa file | **Không có thùng rác**, xóa là mất |
| `rm -r a` | `-r`: xóa thư mục và mọi thứ bên trong | |
| `rm -rf <thư mục>` | `-f`: không hỏi, không báo lỗi | Rất nguy hiểm nếu gõ sai đường dẫn, nhất là khi có `sudo` |

Thử trên máy, sau các lệnh trên (trước khi `rm`):

```text
drwxrwxr-x 3 thanhle thanhle 4096 Nov 26 15:53 a
-rwxrwxr-x 1 thanhle thanhle    0 Nov 26 15:53 chay.sh
-rw-rw-r-- 1 thanhle thanhle    9 Nov 26 15:53 doi-ten.txt
-rw-rw-r-- 1 thanhle thanhle    9 Nov 26 15:53 ghichu.txt
lrwxrwxrwx 1 thanhle thanhle   10 Nov 26 15:53 loi-tat -> ghichu.txt
```

| Thấy gì | Nghĩa |
|---|---|
| `d` ở đầu dòng `a` | Thư mục |
| `l` ở đầu dòng `loi-tat`, và `-> ghichu.txt` | Symlink, trỏ tới `ghichu.txt` |
| `9` | `ghichu.txt` có 9 byte: `xin chao` (8 ký tự) + 1 ký tự xuống dòng |

Symlink trong bài thật: Nginx bật trang mặc định bằng một lối tắt, `ls -l /etc/nginx/sites-enabled/` in ra `default -> /etc/nginx/sites-available/default`.

---

## 38. Sửa file: `nano`

### `sudo nano /etc/nginx/conf.d/nginx-demo.conf`

| Phần | Nghĩa |
|---|---|
| `sudo` | File thuộc root, phải có quyền root mới lưu được |
| `nano` | Trình soạn thảo đơn giản chạy trong terminal |
| `/etc/nginx/conf.d/nginx-demo.conf` | File cần sửa. Chưa có thì nano tạo mới khi lưu |

| Phím trong `nano` | Làm gì |
|---|---|
| `Ctrl+O` rồi `Enter` | Lưu |
| `Ctrl+X` | Thoát. Chưa lưu thì nano hỏi, bấm `Y` để lưu |
| `Ctrl+W` | Tìm chữ |
| `Ctrl+K` | Cắt cả dòng |
| `Ctrl+U` | Dán |

Quy trình sửa cấu hình an toàn:

| Bước | Lệnh | Vì sao |
|---|---|---|
| 1 | `sudo cp nginx-demo.conf nginx-demo.conf.bak` | Giữ bản cũ. Đuôi `.bak` không phải `.conf` nên Nginx không đọc (mục 8) |
| 2 | `sudo nano nginx-demo.conf` | Sửa |
| 3 | `sudo nginx -t` | Kiểm tra trước (mục 4) |
| 4 | `sudo systemctl reload nginx` | Áp dụng |
| Hỏng thì | `sudo cp nginx-demo.conf.bak nginx-demo.conf` | Trả lại bản cũ |

---

## 39. Tìm kiếm: `grep` và `find`

### `grep -rn "listen" /etc/nginx/conf.d/`

**Làm gì:** tìm **chữ bên trong file**.

| Phần | Nghĩa |
|---|---|
| `grep` | Tìm các dòng có chứa chữ cần tìm |
| `-r` | Tìm trong mọi file của thư mục, cả thư mục con |
| `-n` | In kèm số dòng |
| `"listen"` | Chữ cần tìm |
| `/etc/nginx/conf.d/` | Tìm ở đâu |

Kết quả: `/etc/nginx/conf.d/nginx-demo.conf:3:    listen 127.0.0.1:8081;`

| Phần | Nghĩa |
|---|---|
| `/etc/nginx/conf.d/nginx-demo.conf` | File có chữ đó |
| `3` | Dòng số 3 |
| `listen 127.0.0.1:8081;` | Nội dung dòng |

Tùy chọn khác: `-i` không phân biệt hoa thường, `-v` lấy những dòng **không** chứa chữ đó, `-c` chỉ đếm số dòng khớp.

### `find /etc/nginx -name "*.conf"`

**Làm gì:** tìm **file theo tên**.

| Phần | Nghĩa |
|---|---|
| `find` | Tìm file, thư mục |
| `/etc/nginx` | Bắt đầu tìm từ đây, tìm cả thư mục con |
| `-name "*.conf"` | Tên khớp mẫu. `*` là "bất kỳ chữ gì". Để trong nháy cho shell không tự xử lý dấu `*` |

```text
/etc/nginx/nginx.conf
/etc/nginx/fastcgi.conf
/etc/nginx/snippets/fastcgi-php.conf
/etc/nginx/snippets/snakeoil.conf
/etc/nginx/conf.d/nginx-demo.conf
```

Tùy chọn khác: `-type f` chỉ lấy file, `-type d` chỉ lấy thư mục.

---

## 40. User, root và `sudo`

| Lệnh | Từng phần | Kết quả trên máy |
|---|---|---|
| `whoami` | In tên user đang dùng | `thanhle` |
| `id` | In số user (UID) và các nhóm | `uid=1000(thanhle) gid=1000(thanhle) groups=...,4(adm),27(sudo),...,986(docker)` |
| `id www-data` | Xem user khác | `uid=33(www-data) gid=33(www-data) groups=33(www-data)` |

| Khái niệm | Nghĩa |
|---|---|
| UID | Số định danh user. Kernel chỉ làm việc với số, tên là để người đọc |
| root | User số **0**, có toàn quyền trên máy |
| nhóm `sudo` | Thành viên được dùng lệnh `sudo` |
| nhóm `adm` | Thành viên được đọc log hệ thống |
| nhóm `docker` | Thành viên được dùng lệnh `docker` không cần sudo |
| `www-data` | User dành cho dịch vụ web, **không đăng nhập được**. Worker Nginx chạy bằng user này |

| Lệnh | Nghĩa |
|---|---|
| `sudo <lệnh>` | Chạy **một** lệnh bằng quyền root. Hỏi mật khẩu của chính bạn, không phải của root |
| `sudo -u www-data <lệnh>` | Chạy lệnh bằng một user khác, ở đây là `www-data` |
| `sudo -i` | Mở hẳn một shell root (dấu nhắc thành `#`). Gõ `exit` để thoát. Chỉ dùng khi cần |

---

## 41. Quyền trên file

Chuỗi quyền `-rw-r--r--` gồm 1 ký tự loại + 3 cụm, mỗi cụm 3 chữ:

| Vị trí | Của ai |
|---|---|
| Ký tự 1 | Loại: `-` file, `d` thư mục, `l` symlink |
| Cụm 1 | **Chủ** file |
| Cụm 2 | **Nhóm** của file |
| Cụm 3 | **Người khác** (mọi user còn lại, ví dụ `www-data`) |

| Chữ | Với file | Với thư mục | Số |
|---|---|---|---|
| `r` | Đọc nội dung | Xem danh sách bên trong | 4 |
| `w` | Sửa | Tạo, xóa file bên trong | 2 |
| `x` | Chạy như chương trình | **Đi vào** được | 1 |
| `-` | Không có quyền đó | | 0 |

Cộng số của mỗi cụm lại thành quyền dạng số:

| Số | Chữ | Dùng cho |
|---|---|---|
| `644` | `rw-r--r--` | File thường: trang web, file cấu hình |
| `755` | `rwxr-xr-x` | Thư mục, chương trình |
| `600` | `rw-------` | File bí mật, chỉ chủ đọc được |

| Lệnh | Từng phần |
|---|---|
| `chmod 644 index.html` | `chmod`: đổi quyền. `644`: quyền mới |
| `chmod +x chay.sh` | `+x`: thêm quyền chạy cho cả 3 cụm. Trên máy: `-rw-rw-r--` thành `-rwxrwxr-x` |
| `sudo chown www-data:www-data file` | `chown`: đổi chủ. `www-data:www-data`: chủ `:` nhóm |
| `sudo chown -R root:root /srv/nginx-demo` | `-R`: đổi cho cả thư mục và mọi thứ bên trong |

Trang báo **403**: thường là `www-data` không đọc được file, hoặc không đi vào được một thư mục trên đường dẫn. Thử đọc bằng đúng user của worker:

`sudo -u www-data cat /srv/nginx-demo/html/index.html`

Đọc được thì worker cũng đọc được. Báo `Permission denied` thì xem lại quyền của file và từng thư mục cha.

---

## 42. Tiến trình: `ps`, `top`, `kill`

Tiến trình là một chương trình đang chạy. Mỗi tiến trình có một số **PID**.

### `ps aux`

| Phần | Nghĩa |
|---|---|
| `ps` | Liệt kê tiến trình |
| `a` | Của mọi user |
| `u` | Dạng dễ đọc, có cột user, %CPU, %RAM |
| `x` | Lấy cả tiến trình không gắn với terminal nào, tức các dịch vụ chạy nền |

Kiểu `aux` không có dấu `-` là cách viết cũ, vẫn dùng rất phổ biến. Thường nối với `grep` để lọc: `ps aux | grep nginx`.

```text
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root      145822  0.0  0.0  11368  7264 ?        S    10:05   0:00 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
```

| Cột | Nghĩa |
|---|---|
| `USER` | Chạy bằng user nào |
| `PID` | Số định danh tiến trình |
| `%CPU` / `%MEM` | Phần trăm CPU, RAM đang dùng |
| `RSS` | RAM thật đang dùng, đơn vị KB. `7264` ≈ 7 MB |
| `TTY` | Gắn với terminal nào. `?` là không gắn: dịch vụ chạy nền |
| `STAT` | Trạng thái: `S` đang ngủ chờ việc, `R` đang chạy |
| `START` | Giờ bắt đầu |
| `TIME` | Tổng thời gian CPU đã dùng |
| `COMMAND` | Lệnh đã chạy |

Cách khác ngắn hơn: `pgrep -a nginx` (`pgrep`: tìm tiến trình theo tên, `-a`: in cả dòng lệnh).

### `top`

**Làm gì:** xem tiến trình theo thời gian thực, tự làm mới vài giây một lần.

```text
top - 15:53:06 up  6:52,  1 user,  load average: 2,47, 2,21, 2,53
Tasks: 534 total,   3 running, 531 sleeping,   0 stopped,   0 zombie
%Cpu(s): 18,4 us, 12,2 sy,  0,0 ni, 69,4 id,  0,0 wa, ...
MiB Mem :  19741,6 total,   1573,2 free,   9541,4 used,  10346,2 buff/cache
```

| Dòng | Nghĩa |
|---|---|
| `up 6:52` | Máy đã bật 6 giờ 52 phút |
| `load average` | Độ bận trung bình 1, 5, 15 phút qua. So với số nhân CPU (máy này 4) |
| `Tasks` | Tổng số tiến trình, bao nhiêu đang chạy, bao nhiêu đang ngủ |
| `%Cpu(s)`: `us` / `sy` / `id` | Phần trăm CPU cho chương trình / cho kernel / đang rảnh |
| `MiB Mem` | RAM: tổng, trống, đã dùng, đệm |

| Phím trong `top` | Làm gì |
|---|---|
| `P` | Sắp theo CPU |
| `M` | Sắp theo RAM |
| `q` | Thoát |

Máy này có cài `htop`, dễ nhìn hơn `top`, dùng giống vậy.

### `kill`

| Lệnh | Nghĩa |
|---|---|
| `kill <PID>` | Gửi tín hiệu TERM: lịch sự yêu cầu tiến trình tắt |
| `kill -9 <PID>` | Gửi tín hiệu KILL: giết ngay, tiến trình không chặn được. Dùng khi `kill` thường không ăn |

Chi tiết các tín hiệu và thử với Nginx: mục 11.

---

## 43. Dịch vụ: `systemctl` và `journalctl`

Dịch vụ (service) là chương trình chạy nền lâu dài, như Nginx, Docker, SSH. **systemd** là tiến trình số 1, có nhiệm vụ bật và trông các dịch vụ. `systemctl` là lệnh để ra lệnh cho systemd.

| Lệnh | Nghĩa |
|---|---|
| `systemctl status nginx` | Xem trạng thái (đọc chi tiết ở mục 18) |
| `sudo systemctl start nginx` | Bật |
| `sudo systemctl stop nginx` | Tắt |
| `sudo systemctl restart nginx` | Tắt rồi bật lại |
| `sudo systemctl reload nginx` | Bảo dịch vụ đọc lại cấu hình, không tắt |
| `sudo systemctl enable nginx` | Tự bật mỗi khi khởi động máy |
| `sudo systemctl disable nginx` | Bỏ tự bật khi khởi động |
| `systemctl list-units --type=service --state=running` | Liệt kê mọi dịch vụ đang chạy. `--type=service`: chỉ lấy dịch vụ. `--state=running`: chỉ lấy cái đang chạy |

| Lệnh | Nghĩa |
|---|---|
| `journalctl -u nginx` | Xem log systemd ghi về dịch vụ. `-u`: chọn dịch vụ (unit) |
| `journalctl -u nginx -n 50` | 50 dòng cuối |
| `journalctl -u nginx -f` | Đứng chờ dòng mới |
| `journalctl -u nginx --since "10 min ago"` | Chỉ lấy 10 phút gần đây |

Chạy `status`, `list-units`, `journalctl` (chỉ xem) thì không cần `sudo`. Chạy `start`, `stop`, `enable` (thay đổi) thì cần.

---

## 44. Mạng: `ip`, `ping`, `ss`, `curl`

### `ip -br a`

| Phần | Nghĩa |
|---|---|
| `ip` | Xem và chỉnh mạng |
| `-br` | Brief: mỗi card mạng một dòng ngắn |
| `a` | Viết tắt của `addr`: xem địa chỉ IP |

Kết quả (lược bớt):

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
wlp1s0           UP             10.132.168.21/24 ...
docker0          DOWN           172.17.0.1/16 ...
```

| Cột / dòng | Nghĩa |
|---|---|
| Cột 1 | Tên card mạng |
| Cột 2 | `UP` đang bật, `DOWN` đang tắt. `lo` luôn hiện `UNKNOWN`, vẫn bình thường |
| Cột 3 | Địa chỉ IP |
| `lo` | Loopback, `127.0.0.1`: chỉ chính máy này |
| `wlp1s0` | Card WiFi. Máy khác trong mạng gọi tới máy này bằng IP này |
| `docker0`, `br-…`, `veth…` | Mạng ảo do Docker tạo (phần 3) |

### `ping -c 2 8.8.8.8`

| Phần | Nghĩa |
|---|---|
| `ping` | Gửi gói thử tới một máy, xem có tới được và mất bao lâu |
| `-c 2` | Gửi 2 lần rồi dừng. Không có `-c` thì chạy mãi tới khi `Ctrl+C` |
| `8.8.8.8` | Máy chủ DNS của Google, hay dùng để thử mạng ra Internet |

```text
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 57.902/65.698/73.495/7.796 ms
```

| Phần | Nghĩa |
|---|---|
| `2 received, 0% packet loss` | Gửi 2, nhận lại đủ 2: mạng ra ngoài thông |
| `rtt … avg 65.698 ms` | Thời gian đi và về, trung bình khoảng 66 mili giây |

### `ss` và `curl`

| Lệnh | Làm gì | Xem chi tiết |
|---|---|---|
| `ss -ltn` | Xem cổng nào đang có chương trình nghe | Mục 3 |
| `curl http://…` | Gọi thử một trang web từ terminal | Mục 1, 2 |

---

## 45. Cài phần mềm: `apt`

| Lệnh | Nghĩa |
|---|---|
| `sudo apt update` | Tải lại **danh sách** gói mới nhất. Chưa cài gì cả |
| `sudo apt upgrade` | Nâng cấp mọi gói đã cài lên bản mới |
| `sudo apt install nginx` | Cài gói. Thêm `-y` để không bị hỏi lại |
| `sudo apt remove nginx` | Gỡ gói, **giữ lại** file cấu hình |
| `sudo apt purge nginx` | Gỡ gói và cả file cấu hình |
| `apt search <chữ>` | Tìm gói theo tên, mô tả |
| `apt show nginx` | Xem thông tin một gói |
| `apt list --installed` | Liệt kê gói đã cài |

Kết quả `apt list --installed | grep nginx`:

```text
nginx-common/noble-updates,... 1.24.0-2ubuntu7.21 all [installed,automatic]
nginx/noble-updates,noble-security,now 1.24.0-2ubuntu7.21 amd64 [installed]
```

| Phần | Nghĩa |
|---|---|
| `nginx` | Tên gói |
| `noble-updates,…` | Lấy từ kho nào. `noble` là tên Ubuntu 24.04; Linux Mint 22.3 dùng kho này |
| `1.24.0-2ubuntu7.21` | Phiên bản: Nginx `1.24.0`, phần sau là bản đóng gói của Ubuntu |
| `amd64` / `all` | Dành cho CPU 64-bit / dùng được cho mọi loại CPU |
| `[installed]` | Bạn đã tự cài |
| `[installed,automatic]` | Được cài tự động vì gói khác cần |

---

## 46. Ổ đĩa, RAM, CPU

| Lệnh | Từng phần | Kết quả trên máy |
|---|---|---|
| `df -h` | `df`: dung lượng các ổ đĩa. `-h`: đơn vị dễ đọc | `/dev/sda2  879G  298G  537G  36% /` |
| `du -sh /mnt/data/nginx` | `du`: thư mục chiếm bao nhiêu. `-s`: chỉ in tổng. `-h`: dễ đọc | `252K  /mnt/data/nginx` |
| `free -h` | `free`: RAM và swap | Xem bảng dưới |
| `nproc` | Số nhân CPU | `4` |
| `uptime` | Máy bật bao lâu, độ bận | `up 6:47, 1 user, load average: 5,13, 2,82, 2,81` |

Đọc `df -h`: `Size` tổng, `Used` đã dùng, `Avail` còn trống, `Use%` phần trăm, `Mounted on` gắn vào thư mục nào. Ổ đầy 100% thì Nginx không ghi được log.

Kết quả `free -h`:

```text
               total        used        free      shared  buff/cache   available
Mem:            19Gi       9,2Gi       2,0Gi       1,1Gi       9,6Gi        10Gi
Swap:          8,0Gi       212Mi       7,8Gi
```

| Cột | Nghĩa |
|---|---|
| `total` | Tổng RAM |
| `used` | Chương trình đang dùng |
| `free` | Hoàn toàn trống. Nhỏ là bình thường, vì Linux dùng RAM thừa làm bộ đệm |
| `buff/cache` | Bộ đệm. Cần thì Linux trả lại |
| `available` | Số **thật sự còn dùng được**. Nhìn cột này |
| `Swap` | Phần ổ đĩa dùng thay RAM khi thiếu. Chậm hơn RAM nhiều |

---

## 47. Nối lệnh, chuyển kết quả, biến

| Ký hiệu | Nghĩa | Ví dụ |
|---|---|---|
| `\|` | Ống: đưa kết quả lệnh trước vào lệnh sau | `ps aux \| grep nginx` |
| `>` | Ghi kết quả vào file, **ghi đè** | `echo "xin chao" > ghichu.txt` |
| `>>` | Ghi **thêm** vào cuối file | `echo "dong 2" >> ghichu.txt` |
| `2>&1` | Gộp thông báo lỗi vào chung với kết quả thường | `lệnh > ketqua.txt 2>&1` |
| `/dev/null` | "Thùng rác": ghi gì vào cũng mất | `lệnh > /dev/null 2>&1`: bỏ hết |
| `&&` | Lệnh trước **thành công** thì mới chạy lệnh sau | `sudo nginx -t && sudo systemctl reload nginx` |
| `\|\|` | Lệnh trước **lỗi** thì mới chạy lệnh sau | `sudo nginx -t \|\| echo "cấu hình sai"` |
| `;` | Chạy lần lượt, không quan tâm lỗi | `cd /tmp; ls` |
| `$?` | Mã thoát của lệnh vừa chạy. `0` là thành công | Gọi cổng không ai nghe: `curl -s http://127.0.0.1:8099/; echo $?` in `7` |
| `TÊN=giá_trị` | Tạo biến. Không có dấu cách quanh `=` | `M=145822` |
| `$TÊN` | Lấy giá trị biến | `echo $M` |
| `$( … )` | Chạy lệnh bên trong, lấy kết quả | `M=$(cat /run/nginx.pid)` |

Dòng `sudo nginx -t && sudo systemctl reload nginx` nên thuộc lòng: cấu hình sai thì không reload.
