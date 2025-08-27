# 1. Tentukan 'kotak' dasar kita
FROM ubuntu:20.04

# 2. Install web server Nginx di dalamnya
RUN apt-get update && apt-get install -y nginx

# 3. Salin website kita ke folder yang benar di dalam 'kotak'
COPY index.html /var/www/html/

# 4. Perintah untuk menjalankan Nginx saat container dinyalakan
CMD ["nginx", "-g", "daemon off;"]