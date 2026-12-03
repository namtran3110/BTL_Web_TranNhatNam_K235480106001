# BÀI TẬP LỚN HỌC PHẦN: PHÁT TRIỂN ỨNG DỤNG TRÊN NỀN WEB

## Thông tin sinh viên thực hiện

- **Họ và tên:** Trần Nhất Nam
- **Mã sinh viên:** K235480106001
- **Lớp:** K59KMT
- **Học phần:** Phát triển ứng dụng trên nền web
- **Thư mục dự án:** `BTL_Web_TranNhatNam_K235480106001`
- **Kho lưu trữ GitHub (Public):** `https://github.com/namtran3110/BTL_Web_TranNhatNam_K235480106001`
- **Các đường dẫn triển khai thực tế:**
  - Website 1 (Hồ sơ cá nhân): `https://web1.trannhatnam59kmt.id.vn`
  - Website 2 (Ứng dụng gọi API): `https://web2.trannhatnam59kmt.id.vn`
  - Endpoint API Node-RED: `https://web2.trannhatnam59kmt.id.vn/api/quylop`

### Cấu trúc thư mục dự án

```text
BTL_Web_TranNhatNam_K235480106001/
├── docker-compose.yml       # Khởi chạy 5 dịch vụ Microservices
├── .gitignore               # Ẩn file .env và dữ liệu runtime
├── README.md                # Báo cáo chi tiết bài tập
├── images/                  # Chứa toàn bộ ảnh chụp màn hình 
├── nginx/
│   └── conf.d/
│       └── default.conf     # Cấu hình Virtual Host (web1, web2) & Reverse Proxy
├── web1/
│   └── index.html           # Giao diện Website 1
└── web2/
    └── index.html           # Giao diện Website 2 tích hợp fetch() gọi API
```

---

## Mục lục

1. [Bài tập 1: Xây dựng hạ tầng máy chủ và triển khai đa tên miền](#bài-tập-1-xây-dựng-hạ-tầng-máy-chủ-và-triển-khai-đa-tên-miền)
   - [1.1. Môi trường ảo hóa Ubuntu và cấu hình tên miền thật](#11-môi-trường-ảo-hóa-ubuntu-và-cấu-hình-tên-miền-thật)
   - [1.2. Cài đặt Docker, dọn xung đột cũ và tạo dự án mới](#12-cài-đặt-docker-dọn-xung-đột-cũ-và-tạo-dự-án-mới)
   - [1.3. Triển khai 5 dịch vụ bằng Docker Compose](#13-triển-khai-5-dịch-vụ-bằng-docker-compose)
   - [1.4. Cấu hình Nginx chạy độc lập 2 website](#14-cấu-hình-nginx-chạy-độc-lập-2-website)
   - [1.5. Tổng kết và bài học kinh nghiệm (Bài tập 1)](#15-tổng-kết-và-bài-học-kinh-nghiệm-bài-tập-1)
2. [Bài tập 2: Xây dựng và tích hợp dịch vụ API](#bài-tập-2-xây-dựng-và-tích-hợp-dịch-vụ-api)
   - [2.1. Tạo Backend API trên Node-RED](#21-tạo-backend-api-trên-node-red)
   - [2.2. Định tuyến API qua Nginx Reverse Proxy](#22-định-tuyến-api-qua-nginx-reverse-proxy)
   - [2.3. Tích hợp Frontend JavaScript và kiểm thử thực tế](#23-tích-hợp-frontend-javascript-và-kiểm-thử-thực-tế)
   - [2.4. Tổng kết và bài học kinh nghiệm (Bài tập 2)](#24-tổng-kết-và-bài-học-kinh-nghiệm-bài-tập-2)

---

## Bài tập 1: Xây dựng hạ tầng máy chủ và triển khai đa tên miền

### 1.1. Môi trường ảo hóa Ubuntu và cấu hình tên miền thật

Để làm môi trường chạy máy chủ Linux, em cài đặt và sử dụng máy ảo Ubuntu chạy trên **VMware Workstation Pro 17**. Về tên miền, em đăng ký tên miền thật `trannhatnam59kmt.id.vn` trên Mắt Bão, sau đó trỏ DNS về **Cloudflare** và tạo Tunnel tên `ubuntu-tunnels` để public các dịch vụ từ máy ảo ra Internet qua HTTPS mà không cần mở port trên router mạng.

![Giao diện VMware Workstation Pro 17](images/H1.0%20-%20giao%20dien%20vmware.png)
*Hình 1: Máy ảo Ubuntu chạy trên VMware Workstation Pro 17.*

![Tên miền thật trên Mắt Bão](images/H1.1%20-%20dang%20ky%20ten%20mien%20that%20tren%20Matbao.png)
*Hình 2: Tên miền `trannhatnam59kmt.id.vn` đang hoạt động trên trang quản lý Mắt Bão.*

![Cloudflare Tunnel Healthy](images/H1.2%20-%20khoi%20tao%20tunnel%20tren%20cloud%20thanh%20cong.png)
*Hình 3: Cloudflare Tunnel `ubuntu-tunnels` kết nối thành công và báo trạng thái Healthy.*

![Gán tên miền phụ vào Tunnel](images/H1.3%20-%20gan%202%20ten%20mien%20tam%20thoi%20vao%20tunnel.png)
*Hình 4: Khai báo các sub-domain `web1`, `web2` và `pma` trên Cloudflare Tunnel.*

### 1.2. Cài đặt Docker, dọn xung đột cũ và tạo dự án mới

Trên máy ảo Ubuntu, em đã cài đặt hoàn chỉnh **Docker Engine**, **Docker Compose plugin** và **Git** để phục vụ việc điều phối container và quản lý mã nguồn. Trước khi dựng dự án mới, em mở Terminal xác minh phiên bản các công cụ (`Docker 29.1.3`, `Docker Compose 2.40.3`, `Git 2.53.0`) và kiểm tra trạng thái container bằng `docker ps -a`. Kết quả cho thấy các container của bài thực hành `~/LTWeb` trước đó vẫn đang chạy ngầm và chiếm sẵn các cổng `80`, `1880`, `8080`, nên em phải tắt và gỡ bỏ toàn bộ cụm cũ trước.

```bash
docker --version && docker compose version && git --version
docker ps -a
cd ~/LTWeb && docker compose down
docker stop cloudflare && docker rm cloudflare
```

![Kiểm tra Docker và container hiện có](images/H2.0%20-%20kiem%20tra%20docker%20&%20cac%20container%20da%20cai%20dat.png)
*Hình 5: Xác minh phiên bản Docker, Docker Compose, Git và các container đang chạy.*

![Tắt dự án cũ](images/H2.1%20-%20tat%20hoan%20toan%20du%20an%20bai%20tap%20ltweb%20truoc%20do%20de%20chay%20BTL%20moi.png)
*Hình 6: Dừng toàn bộ container cũ để giải phóng cổng và tránh trùng Tunnel.*

Tiếp theo, em tạo thư mục gốc đúng quy cách `BTL_Web_TranNhatNam_K235480106001` cùng các thư mục con cần thiết, đồng thời sao chép `TUNNEL_TOKEN` sang file `.env` mới:

```bash
mkdir -p ~/BTL_Web_TranNhatNam_K235480106001/{images,nginx/conf.d,web1,web2,nodered-data}
cd ~/BTL_Web_TranNhatNam_K235480106001
cp ~/LTWeb/.env ./.env
```

![Tạo cấu trúc thư mục dự án](images/H2.2%20-%20tao%20cau%20truc%20thu%20muc%20du%20an%20moi%20va%20chuyen%20tunnel_token%20sang%20.env%20moi.png)
*Hình 7: Khởi tạo cây thư mục dự án mới `BTL_Web_TranNhatNam_K235480106001`.*

Vì bài tập yêu cầu đẩy toàn bộ mã nguồn lên GitHub ở chế độ Public, em tách toàn bộ `TUNNEL_TOKEN` và mật khẩu MariaDB vào file `.env`, sau đó tạo file `.gitignore` để Git bỏ qua file này khi push:

```gitignore
# Bảo mật: tuyệt đối không đẩy token & mật khẩu lên GitHub Public
.env

# Dữ liệu runtime sinh ra tự động của Node-RED / Database
nodered-data/
db_data/
*.log
.DS_Store
```

![Nội dung file gitignore](images/H2.5%20-%20noi%20dung%20file%20gitignore.png)
*Hình 8: File `.gitignore` chặn đẩy `.env` và dữ liệu tạm lên kho lưu trữ công khai.*

### 1.3. Triển khai 5 dịch vụ bằng Docker Compose

Em tạo một mạng bridge nội bộ tên `btl_web_net` trong `docker-compose.yml` để cả 5 container (`nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`) có thể gọi nhau trực tiếp bằng tên dịch vụ. Luồng đi của gói tin như sau:

```text
Trình duyệt (HTTPS) ──► Cloudflare Tunnel ──► [btl_cloudflared]
                                                     │ http://nginx:80
                                                     ▼
                                                [btl_nginx] ──► web1 / web2
                                                /         \
                          (proxy /api/...)     /           \
                                              ▼             ▼
                                       [btl_nodered]  [btl_phpmyadmin] ──► [btl_mariadb]
```

Nội dung tệp `docker-compose.yml`:

```yaml
services:
  nginx:
    image: nginx:alpine
    container_name: btl_nginx
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./web1:/usr/share/nginx/html/web1:ro
      - ./web2:/usr/share/nginx/html/web2:ro
    depends_on:
      - nodered
      - phpmyadmin
    networks:
      - btl_web_net

  nodered:
    image: nodered/node-red:latest
    container_name: btl_nodered
    restart: unless-stopped
    ports:
      - "1880:1880"
    volumes:
      - nodered_data:/data
    networks:
      - btl_web_net

  mariadb:
    image: mariadb:10.11
    container_name: btl_mariadb
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - btl_web_net

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: btl_phpmyadmin
    restart: unless-stopped
    ports:
      - "8080:80"
    environment:
      PMA_HOST: mariadb
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
    depends_on:
      - mariadb
    networks:
      - btl_web_net

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: btl_cloudflared
    restart: unless-stopped
    command: tunnel --no-autoupdate run --token ${TUNNEL_TOKEN}
    depends_on:
      - nginx
    networks:
      - btl_web_net

volumes:
  nodered_data:
  db_data:

networks:
  btl_web_net:
    driver: bridge
```

![Khởi tạo docker-compose.yml](images/H2.6%20-%20khoi%20tao%20docker-compose.yml.png)
*Hình 9: Soạn thảo tệp `docker-compose.yml` trong VS Code.*

Khởi chạy cụm container và kiểm tra log kết nối của `btl_cloudflared`:

```bash
docker compose up -d
docker compose ps
docker compose logs --tail=20 cloudflared
```

![Khởi chạy 5 container hoàn tất](images/H2.7%20-%20khoi%20chay%205%20container%20hoan%20tat.png)
*Hình 10: Cả 5 container đều lên trạng thái `Up` và `btl_cloudflared` đã đăng ký kết nối Tunnel.*

Trên trang quản trị Cloudflare Zero Trust, em kiểm tra lại phần Public Hostname cho cả hai tên miền phụ `web1.trannhatnam59kmt.id.vn` và `web2.trannhatnam59kmt.id.vn` đều trỏ về Service URL là `http://nginx:80`:

![Service URL cho web1](images/H2.8%20-%20dien%20Service%20URL%20cho%20web1.png)
*Hình 11: Cấu hình Service URL `http://nginx:80` cho `web1.trannhatnam59kmt.id.vn`.*

![Service URL cho web2](images/H2.9%20-%20dien%20Service%20URL%20cho%20web2.png.png)
*Hình 12: Cấu hình Service URL `http://nginx:80` cho `web2.trannhatnam59kmt.id.vn`.*

### 1.4. Cấu hình Nginx chạy độc lập 2 website

Em tạo 2 giao diện riêng biệt tại `web1/index.html` (trang giới thiệu thông tin cá nhân và kiến trúc 5 dịch vụ) và `web2/index.html` (khung ứng dụng web tích hợp API). Trên giao diện cả hai trang đều hiển thị rõ họ tên **Trần Nhất Nam**, mã sinh viên **K235480106001**, lớp **K59KMT** và học phần **Lập trình Web**.

Trích đoạn mã nguồn HTML hiển thị thông tin định danh sinh viên trong `web1/index.html`:

```html
<header class="hero">
  <div class="badge">WEBSITE 1 • MULTI-DOMAIN HOSTING (NGINX VIRTUAL HOST)</div>
  <h1>Trần Nhất Nam</h1>
  <p>Hệ thống triển khai hạ tầng Microservices bằng Docker Compose &amp; Cloudflare Tunnel</p>
  <div class="info-grid">
    <div class="info-item"><span>Họ và tên</span><strong>Trần Nhất Nam</strong></div>
    <div class="info-item"><span>Mã sinh viên</span><strong>K235480106001</strong></div>
    <div class="info-item"><span>Lớp</span><strong>K59KMT</strong></div>
    <div class="info-item"><span>Học phần</span><strong>Lập trình Web</strong></div>
  </div>
</header>
```

![Code HTML cho web1](images/H3.0%20-%20tao%20giao%20dien%20html%20cho%20web1.png)
*Hình 13: Soạn mã nguồn giao diện `web1/index.html`.*

![Code HTML cho web2](images/H3.1%20-%20tao%20giao%20dien%20html%20cho%20web2.png)
*Hình 14: Soạn mã nguồn giao diện `web2/index.html`.*

Trong container `nginx:alpine`, tệp cấu hình gốc `/etc/nginx/nginx.conf` mặc định tự động nạp toàn bộ các tệp cấu hình con nằm trong `/etc/nginx/conf.d/*.conf` thông qua chỉ thị `include`. Vì vậy, để 1 container Nginx phục vụ độc lập 2 tên miền phụ cùng đi vào cổng `80`, em mount thư mục `./nginx/conf.d` vào container và khai báo 2 khối `server` (Virtual Host) trong `nginx/conf.d/default.conf`:

```nginx
# Virtual Host 1: Website Portfolio cá nhân
server {
    listen 80;
    server_name web1.trannhatnam59kmt.id.vn;

    root /usr/share/nginx/html/web1;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

# Virtual Host 2: Website Ứng dụng tích hợp API
server {
    listen 80;
    server_name web2.trannhatnam59kmt.id.vn;

    root /usr/share/nginx/html/web2;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

![Cấu hình default.conf](images/H3.2%20-%20tao%20va%20cau%20hinh%20file%20default%20conf.png)
*Hình 15: Khai báo 2 Virtual Host độc lập trong `nginx/conf.d/default.conf`.*

Kiểm tra cú pháp cấu hình và nạp lại Nginx:

```bash
docker exec btl_nginx nginx -t
docker exec btl_nginx nginx -s reload
```

![Kiểm tra cú pháp và reload Nginx](images/H3.3%20-%20kiem%20tra%20cu%20phap%20nginx%20va%20nap%20lai%20cau%20hinh.png)
*Hình 16: Lệnh `nginx -t` báo hợp lệ (`syntax is ok`) và reload thành công.*

Mở trình duyệt kiểm tra thực tế trên cả hai tên miền HTTPS:

![Giao diện web1 trên trình duyệt](images/H3.4%20-%20giao%20dien%20web1.png)
*Hình 17: Website 1 hiển thị đầy đủ thông tin sinh viên tại `https://web1.trannhatnam59kmt.id.vn`.*

![Giao diện web2 trên trình duyệt](images/H3.5%20-%20giao%20dien%20web2.png)
*Hình 18: Website 2 chạy độc lập tại `https://web2.trannhatnam59kmt.id.vn`.*

### 1.5. Tổng kết và bài học kinh nghiệm (Bài tập 1)

Trong quá trình dựng hạ tầng Bài tập 1, em gặp phải một số lỗi thực tế và rút ra kinh nghiệm như sau:

- **Lỗi trùng cổng và trùng Tunnel với dự án cũ:** Lúc kiểm tra bằng `docker ps -a`, em thấy cụm container của thư mục `~/LTWeb` cũ vẫn đang chạy ngầm và chiếm cổng `80:80`, `1880:1880`, `8080:80` kèm một container `cloudflare` chạy lẻ. Nếu khởi chạy dự án mới ngay sẽ bị báo lỗi cấp phát cổng. Em đã xử lý bằng cách chạy `docker compose down` ở thư mục cũ và xóa container thừa trước khi `up` cụm mới.
- **Lỗi `empty compose file`:** Khi chạy lệnh `docker compose up -d` lần đầu, Terminal báo file rỗng vì em mới dán nội dung vào VS Code nhưng quên nhấn `Ctrl + S` để lưu xuống ổ đĩa. Sau khi lưu lại đầy đủ các file thì cả 5 container lên bình thường.
- **Vấn đề bảo mật khi dùng GitHub Public:** Ban đầu em có viết mật khẩu MariaDB trực tiếp trong `docker-compose.yml` và chụp ảnh màn hình lúc đang mở file `.env` có hiện chuỗi `TUNNEL_TOKEN`. Sau khi rà soát lại, em đã tách toàn bộ mật khẩu sang `.env`, đưa `.env` vào `.gitignore` và loại bỏ các ảnh chụp có lộ token khỏi thư mục `images/` trước khi push.
- **Kiến thức nắm được:** Hiểu rõ cách Nginx phân biệt nhiều tên miền đi chung cổng `80` thông qua trường `Host` trong HTTP Request Header so khớp với `server_name`, cũng như cách các container trong cùng mạng Docker `btl_web_net` gọi nhau qua tên service (`http://nginx:80`) thay vì địa chỉ IP.

---

## Bài tập 2: Xây dựng và tích hợp dịch vụ API

### 2.1. Tạo Backend API trên Node-RED

Em mở trình duyệt trên máy ảo Ubuntu truy cập giao diện Node-RED tại `http://localhost:1880`. Tại đây em kéo 3 node `http in`, `function` và `http response` rồi nối dây tuần tự để tạo endpoint `GET /api/quylop`.

![Truy cập Node-RED](images/H3.6%20-%20truy%20cap%20node-RED.png)
*Hình 19: Mở giao diện quản trị Node-RED trên cổng `1880`.*

![3 node chính trên Node-RED](images/H3.7%20-%203%20node%20thuc%20thi%20chinh.png)
*Hình 20: Luồng xử lý API gồm 3 node `http in` -> `function` -> `http response`.*

Thuật toán em viết trong node `function` (`Xu ly thuat toan Quy lop K59KMT`) dùng để quản lý dữ liệu quỹ lớp K59KMT: nhận 2 tham số truy vấn tùy chọn là `search` (tìm theo tên/MSV) và `min_money` (lọc theo mức đóng tối thiểu), sau đó sắp xếp danh sách giảm dần theo số tiền đóng góp, tự động tính tổng quỹ, mức đóng trung bình, tìm người đóng cao nhất và đóng gói JSON đúng cấu trúc yêu cầu (`ok`, `msg`, `dssv`):

```javascript
const rawList = [
    { name: "Trần Nhất Nam", msv: "K235480106001", money: 250000 },
    { name: "Nguyễn Minh Sang", msv: "K235480106002", money: 150000 },
    { name: "David Nguyễn", msv: "K235480106003", money: 300000 },
    { name: "Lê Thu Hà", msv: "K235480106004", money: 200000 },
    { name: "Phạm Quốc Anh", msv: "K235480106005", money: 120000 },
    { name: "Vũ Hoàng Long", msv: "K235480106006", money: 180000 }
];

const query = msg.req.query || {};
const search = (query.search || "").trim().toLowerCase();
const minMoney = Number(query.min_money) || 0;

let filtered = rawList.filter(sv => {
    const matchName = !search || sv.name.toLowerCase().includes(search) || sv.msv.toLowerCase().includes(search);
    const matchMoney = sv.money >= minMoney;
    return matchName && matchMoney;
});
filtered.sort((a, b) => b.money - a.money);

const totalMoney = filtered.reduce((sum, sv) => sum + sv.money, 0);
const avgMoney = filtered.length > 0 ? Math.round(totalMoney / filtered.length) : 0;
const topStudent = filtered.length > 0 ? filtered[0] : null;

msg.payload = {
    ok: 1,
    msg: "thành công",
    meta: {
        author: "Trần Nhất Nam - K235480106001 - K59KMT",
        so_luong: filtered.length,
        tong_tien: totalMoney,
        trung_binh: avgMoney,
        top_dong_gop: topStudent ? topStudent.name : "Không có dữ liệu",
        timestamp: new Date().toISOString()
    },
    dssv: filtered
};

msg.headers = { "Content-Type": "application/json; charset=utf-8" };
return msg;
```

![Thiết lập node http in](images/H3.8%20-%20thiet%20lap%20cho%20HTTP%20in.png)
*Hình 21: Cấu hình phương thức `GET` và đường dẫn `/api/quylop` cho node `http in`.*

![Thiết lập node function](images/H3.9%20-%20thiet%20lap%20cho%20ham.png)
*Hình 22: Cài đặt mã xử lý lọc, sắp xếp và đóng gói JSON trong node `function`.*

![Thiết lập node http response](images/H3.10%20-%20thiet%20lap%20cho%20HTTP%20respon.png)
*Hình 23: Thiết lập mã phản hồi `200` cho node `http response` và Deploy.*

### 2.2. Định tuyến API qua Nginx Reverse Proxy

Để trang web HTTPS `web2.trannhatnam59kmt.id.vn` gọi được API từ Node-RED mà không bị trình duyệt chặn do khác nguồn (CORS) hoặc gọi HTTP từ trang HTTPS (Mixed Content), em thêm khối `location /api/` vào Virtual Host của `web2` trong `nginx/conf.d/default.conf`:

```nginx
    # Định tuyến toàn bộ request /api/... sang container nodered qua mạng nội bộ Docker
    location /api/ {
        proxy_pass http://nodered:1880;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
```

![Cấu hình Reverse Proxy](images/H3.11%20-%20cau%20hinh%20Nginx%20Reverse%20Proxy.png)
*Hình 24: Thêm khối `location /api/` trỏ về `http://nodered:1880` trong `default.conf`.*

![Nạp lại cấu hình Nginx](images/H3.12%20-%20nap%20lai%20cau%20hinh%20nginx.png)
*Hình 25: Kiểm tra cú pháp bằng `nginx -t` và reload lại container `btl_nginx`.*

Kiểm thử trực tiếp đường dẫn `https://web2.trannhatnam59kmt.id.vn/api/quylop` trên trình duyệt (bật chế độ *Pretty-print*):

![Kết quả JSON trả về từ API](images/H3.13%20-%20thu%201%20lenh%20goi%20API%20va%20da%20tra%20ve%20ket%20qua%20nhu%20mong%20doi.png)
*Hình 26: API trả về JSON tiếng Việt chuẩn UTF-8 với `"ok": 1`, `"msg": "thành công"`.*

### 2.3. Tích hợp Frontend JavaScript và kiểm thử thực tế

Em cập nhật lại file `web2/index.html` để bổ sung giao diện bảng điều khiển gồm ô tìm kiếm, bộ lọc mức đóng tối thiểu, 4 thẻ thống kê KPI, bảng xếp hạng có thanh tỷ lệ phần trăm và phần xem nhanh JSON gốc. Ở tầng JavaScript, em dùng `fetch('/api/quylop')` (đường dẫn tương đối cùng tên miền HTTPS) để gửi yêu cầu, bắt lỗi bằng `try/catch` và tự động cập nhật giao diện DOM:

```javascript
async function loadQuyLop() {
  const params = new URLSearchParams();
  if (searchInput.value.trim()) params.append('search', searchInput.value.trim());
  if (Number(minMoneySelect.value) > 0) params.append('min_money', minMoneySelect.value);

  const url = '/api/quylop' + (params.toString() ? '?' + params.toString() : '');
  setStatus('loading', 'Đang gửi yêu cầu tới ' + url + ' ...');

  const t0 = performance.now();
  try {
    const res = await fetch(url);
    if (!res.ok) throw new Error('HTTP ' + res.status + ' ' + res.statusText);
    const data = await res.json();
    const elapsed = Math.round(performance.now() - t0);

    if (data.ok !== 1) throw new Error(data.msg || 'API trả về trạng thái lỗi');

    document.getElementById('kpiCount').textContent = data.meta.so_luong + ' SV';
    document.getElementById('kpiTotal').textContent = formatVND(data.meta.tong_tien);
    document.getElementById('kpiAvg').textContent = formatVND(data.meta.trung_binh);
    document.getElementById('kpiTop').textContent = data.meta.top_dong_gop;

    const maxMoney = data.dssv[0]?.money || 1;
    tableBody.innerHTML = data.dssv.map((sv, idx) => `
      <tr>
        <td><span class="rank-badge">${idx + 1}</span></td>
        <td><strong>${sv.name}</strong></td>
        <td><code>${sv.msv}</code></td>
        <td class="money">${formatVND(sv.money)}</td>
        <td><div class="bar-bg"><div class="bar-fill" style="width:${Math.round((sv.money / maxMoney) * 100)}%"></div></div></td>
      </tr>
    `).join('');

    rawJson.textContent = JSON.stringify(data, null, 2);
    setStatus('success', `Thành công (ok: ${data.ok} - "${data.msg}") • Phản hồi từ Node-RED trong ${elapsed} ms • URL: ${url}`);
  } catch (err) {
    setStatus('error', 'Lỗi khi gọi API: ' + err.message);
  }
}
```

![Cập nhật code web2/index.html](images/H4.0%20-%20cap%20nhat%20giao%20dien%20web2%20truc%20quan.png)
*Hình 27: Hoàn thiện mã HTML/CSS/JS gọi `fetch()` trong `web2/index.html`.*

Khi mở lại `https://web2.trannhatnam59kmt.id.vn`, giao diện tự động gọi API, nhận phản hồi từ Node-RED trong khoảng `230 ms` và hiển thị trực quan đầy đủ 6 sinh viên với tổng quỹ `1.200.000 đ`.

![Giao diện web2 hoàn chỉnh](images/H4.1%20-%20giao%20dien%20hoan%20chinh,%20lenh%20goi%20API%20khong%20gap%20loi.png)
*Hình 28: Giao diện Dashboard `web2` hiển thị dữ liệu từ Node-RED trực quan, không lỗi.*

Em tiếp tục mở **DevTools (F12) -> Tab Network** và thử chọn bộ lọc *"Từ 200.000đ trở lên"* (`?min_money=200000`). Kết quả yêu cầu `GET https://web2.trannhatnam59kmt.id.vn/api/quylop?min_money=200000` trả về **`200 OK`**, danh sách rút gọn chính xác còn 3 sinh viên (tổng `750.000 đ`) và không phát sinh bất kỳ lỗi CORS hay Mixed Content nào.

![Kiểm thử DevTools Network](images/H4.2%20-%20thu%20dieu%20kien%20loc%20du%20lieu,%20node%20xu%20ly%20chinh%20xac%20tra%20ve%20du%20lieu%20phu%20hop.png)
*Hình 29: Kiểm thử lọc dữ liệu trên DevTools Network trả về `200 OK` với `Content-Type: application/json; charset=utf-8`.*

### 2.4. Tổng kết và bài học kinh nghiệm (Bài tập 2)

- **Lỗi `404 Not Found` khi kiểm thử API lần đầu:** Khi mới reload Nginx xong, em mở trình duyệt test API thì gặp trang `404 Not Found`. Kiểm tra lại thanh địa chỉ mới phát hiện mình gõ nhầm sang `web1.trannhatnam59kmt.id.vn/api/quylop`, trong khi khối `location /api/` chỉ khai báo bên Virtual Host của `web2`. Đổi lại đúng tên miền `web2` thì API trả JSON bình thường.
- **Hiểu rõ vai trò của Nginx Reverse Proxy:** Thay vì mở cổng `1880` của Node-RED ra ngoài Internet (vừa kém bảo mật vừa dễ dính lỗi Mixed Content và CORS khi gọi từ trang HTTPS), việc để Nginx đứng trung gian nhận request HTTPS cùng tên miền (`fetch('/api/quylop')`) rồi chuyển tiếp nội bộ qua `proxy_pass http://nodered:1880;` giúp luồng dữ liệu sạch, an toàn và ổn định hơn nhiều.
- **Lưu ý về địa chỉ nội bộ trong Docker:** Bên trong container `btl_nginx`, `localhost` trỏ về chính Nginx chứ không phải máy chủ Ubuntu hay Node-RED, vì vậy bắt buộc phải dùng tên service `nodered:1880` để Docker DNS tự phân giải trong mạng `btl_web_net`.
