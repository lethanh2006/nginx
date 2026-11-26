# Build từ thư mục gốc dự án: docker build -f 02-docker/Dockerfile -t nginx-demo:1.0 .
FROM nginx:1.29-alpine
COPY 02-docker/default.conf /etc/nginx/conf.d/default.conf
COPY site/ /usr/share/nginx/html/
