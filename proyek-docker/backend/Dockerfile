# 1. Mulai dari image dasar yang sudah terinstall Node.js
FROM node:18-alpine

# 2. Menentukan folder kerja di dalam container
WORKDIR /app

# 3. Salin file aplikasi kita ke dalam folder kerja
COPY app.js .

# 4. Install library 'express' yang dibutuhkan oleh app.js
RUN npm install express

# 5. Perintah untuk menjalankan aplikasi Node.js
CMD ["node", "app.js"]