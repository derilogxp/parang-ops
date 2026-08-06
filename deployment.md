# Panduan Deployment Parang Ops ke Server (Multi-Project Environment)

Dokumen ini berisi panduan *step-by-step* deployment aplikasi **Parang Ops** (Backend Express + Prisma PostgreSQL & Frontend React + Vite) ke VPS Linux (Ubuntu 20.04/22.04/24.04 LTS) yang **berdampingan dengan proyek lain** (misalnya Laravel + React di `/var/www/coffeeshop-task-management-system`).

---

## Architecture Overview

- **Frontend**: React 18 + TypeScript + Tailwind CSS (Vite)  
  - Di-build menjadi statis HTML/CSS/JS (`/var/www/parang-ops/frontend/dist`), dilayani langsung oleh **Nginx**.
- **Backend**: Node.js + Express + TypeScript + Prisma ORM  
  - Di-build ke JS (`/var/www/parang-ops/backend/dist`), dijalankan menggunakan process manager **PM2** (Process name: `parang-ops-backend`) di Port `4000` (atau port lain yang bebas).
- **Database**: **PostgreSQL**  
  - Berjalan secara lokal (dapat berdampingan dengan MySQL/MariaDB milik proyek Laravel) atau managed service.
- **Reverse Proxy & SSL**: **Nginx** + **Let's Encrypt (Certbot)**  
  - Nginx menangani Virtual Host (Server Block) khusus domain Parang Ops, mengisolasi routing dari proyek lain di server.

---

## 1. Prasyarat Server (Prerequisites)

Sebelum memulai, pastikan:
1. VPS Ubuntu Linux dengan user deployment khusus (misal: user `deploy` dengan akses `sudo`).
2. Nama Domain / Subdomain tersendiri yang sudah dipoint (A Record) ke IP Server Anda (misal: `ops.domainanda.com`).
3. Port `80` (HTTP), `443` (HTTPS), dan `22` (SSH) terbuka di Firewall (UFW / Cloud Security Group).
4. Pengecekan ketersediaan port backend (default `4000`).

---

## 2. Persiapan Server & Pengecekan Ketersediaan Port

Masuk ke server menggunakan user deployment Anda (contoh: `deploy`):
```bash
ssh deploy@ip-server-anda
```

### 2.1 Cek Ketersediaan Port Backend (Port 4000)
Karena server sudah memiliki proyek lain, pastikan port `4000` belum digunakan oleh aplikasi Node.js/Service lain:
```bash
sudo ss -tulpn | grep 4000
# atau
sudo lsof -i :4000
```
*Jika port 4000 sudah terpakai oleh aplikasi lain, Anda dapat menggunakan port alternatif (misal: `4001` atau `4002`) pada file `.env` backend dan konfigurasi Nginx.*

### 2.2 Verifikasi Paket System & Dependensi Node.js
Pastikan Node.js (v20 LTS) dan PM2 sudah terpasang. Jika belum:
```bash
# Update repository
sudo apt update && sudo apt install -y curl git build-essential ufw nginx

# Install Node.js v20 (jika belum ada)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Install PM2 secara global
sudo npm install -g pm2
```

### 2.3 Setup PostgreSQL Database
*(Abaikan jika PostgreSQL sudah dikonfigurasi atau menggunakan DBaaS/Supabase/Neon)*

Jika server sebelumnya menggunakan MySQL untuk Laravel, install PostgreSQL secara berdampingan:
```bash
sudo apt install -y postgresql postgresql-contrib
sudo systemctl start postgresql
sudo systemctl enable postgresql

# Buat database & user untuk Parang Ops
# Jalankan perintah pembuat database & user
sudo -u postgres psql -c "CREATE DATABASE parang_ops;"
sudo -u postgres psql -c "CREATE USER parang_user WITH ENCRYPTED PASSWORD 'PasswordKuatAnda123!';"
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE parang_ops TO parang_user;"
sudo -u postgres psql -d parang_ops -c "GRANT ALL ON SCHEMA public TO parang_user;"
```

Atau secara interaktif di dalam prompt `psql` (`sudo -u postgres psql`):
```sql
CREATE DATABASE parang_ops;
CREATE USER parang_user WITH ENCRYPTED PASSWORD 'PasswordKuatAnda123!';
GRANT ALL PRIVILEGES ON DATABASE parang_ops TO parang_user;

-- Tekan Enter setelah \c parang_ops sebelum menjalankan perintah GRANT berikutnya
\c parang_ops
GRANT ALL ON SCHEMA public TO parang_user;
\q
```

---

## 3. Clone Repository & Environment Setup

### 3.1 Clone Repository di `/var/www/`
Letakkan proyek di `/var/www/parang-ops` agar terstruktur rapi berdampingan dengan `/var/www/coffeeshop-task-management-system`:

```bash
cd /var/www
# Menggunakan HTTPS biasa (Prompt username & password/PAT):
sudo git clone https://github.com/username/parang-ops.git

# ATAU langsung menyertakan Personal Access Token (PAT):
# sudo git clone https://<TOKEN_ANDA>@github.com/username/parang-ops.git

# Set kepemilikan direktori ke user deploy
sudo chown -R deploy:deploy /var/www/parang-ops
cd /var/www/parang-ops
```

### 3.2 Setup Environment File (.env) Backend
Buat file `.env` di direktori `backend/`:
```bash
cd /var/www/parang-ops/backend
cp .env.example .env
nano .env
```

Isikan konfigurasi produksi (sesuaikan port jika 4000 terpakai):
```env
DATABASE_URL="postgresql://parang_user:PasswordKuatAnda123!@localhost:5432/parang_ops?schema=public"
PORT=4000
NODE_ENV=production
```

---

## 4. Build & Jalankan Backend (PM2)

### 4.1 Install Dependensi & Migrate Database
```bash
cd /var/www/parang-ops/backend

# Pastikan seluruh folder dimiliki oleh user deploy (mencegah 'Permission Denied' pada node_modules)
sudo chown -R deploy:deploy /var/www/parang-ops

# Install dependensi (JANGAN gunakan sudo saat npm install)
npm install

# Generate Prisma Client & Jalankan Migrasi Production
npx prisma generate
npx prisma migrate deploy

# Compile TypeScript ke JavaScript (dist/)
npm run build
```

### 4.2 Jalankan Backend dengan PM2
Jalankan proses backend dengan nama unik `parang-ops-backend` di bawah user `deploy`:
```bash
pm2 start dist/server.js --name "parang-ops-backend"

# Simpan daftar proses PM2
pm2 save

# Konfigurasi PM2 auto-restart saat reboot
pm2 startup
# (Jalankan perintah sudo yang dimunculkan oleh PM2 di layar terminal Anda)
```

Verifikasi status backend:
```bash
pm2 status
curl http://localhost:4000/health
# Output diharapkan: {"status":"ok","service":"parang-ops-backend"}
```

---

## 5. Build Frontend

```bash
cd /var/www/parang-ops/frontend

# Pastikan hak akses folder dimiliki user deploy & executable pada node_modules
sudo chown -R deploy:deploy /var/www/parang-ops
chmod -R +x /var/www/parang-ops/frontend/node_modules/.bin 2>/dev/null || true

# Install dependensi & build static bundle
npm install
npm run build
```
Hasil build akan berada di `/var/www/parang-ops/frontend/dist`.

---

## 6. Konfigurasi Nginx Web Server (Virtual Host Isolasi)

> [!IMPORTANT]
> **PENTING:** Jangan menghapus file `/etc/nginx/sites-enabled/default` atau mengubah konfigurasi proyek lain (`coffeeshop-task-management-system`). Buatlah file konfigurasi baru khusus untuk Parang Ops.

Buat file konfigurasi Nginx baru:
```bash
sudo nano /etc/nginx/sites-available/parang-ops
```

Isikan konfigurasi Virtual Host berikut (sesuaikan `server_name` dan `proxy_pass` port):

```nginx
server {
    listen 80;
    server_name ops.domainanda.com; # Domain/Subdomain khusus Parang Ops

    # Client Max Body Size (untuk upload gambar/foto staff)
    client_max_body_size 15M;

    # Root ke hasil build Frontend Parang Ops
    root /var/www/parang-ops/frontend/dist;
    index index.html;

    # Gzip Compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

    # Route Frontend (SPA Fallback ke index.html)
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Proxy API Request ke Backend Express Parang Ops (Port 4000)
    location /api/ {
        proxy_pass http://127.0.0.1:4000/api/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Timeout settings
        proxy_read_timeout 90;
        proxy_connect_timeout 90;
    }

    # Cache static assets (JS, CSS, Images, Fonts)
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 30d;
        add_header Cache-Control "public, no-transform";
    }

    error_log  /var/log/nginx/parang-ops-error.log;
    access_log /var/log/nginx/parang-ops-access.log;
}
```

### 6.1 Aktifkan Virtual Host Parang Ops
```bash
# Buat symbolic link ke sites-enabled
sudo ln -s /etc/nginx/sites-available/parang-ops /etc/nginx/sites-enabled/

# Test sintaks konfigurasi Nginx tanpa mengganggu situs aktif
sudo nginx -t

# Jika 'syntax is ok', reload Nginx
sudo systemctl reload nginx
```

---

## 7. Install SSL / HTTPS (Certbot Let's Encrypt)

Pasang sertifikat SSL khusus domain Parang Ops tanpa mempengaruhi SSL proyek lain:
```bash
sudo apt install -y certbot python3-certbot-nginx

# Request sertifikat SSL spesifik untuk domain Parang Ops
sudo certbot --nginx -d ops.domainanda.com
```
Certbot akan secara otomatis memperbarui file `/etc/nginx/sites-available/parang-ops` dengan konfigurasi HTTPS (Port 443) dan membuat perpanjangan otomatis (*auto-renewal*).

---

## 8. Script Otomatisasi Redeploy (`deploy.sh`)

Buat script `deploy.sh` di root proyek `/var/www/parang-ops` agar mempermudah update di kemudian hari:

```bash
cd /var/www/parang-ops
nano deploy.sh
```

Isikan kode script berikut:
```bash
#!/bin/bash
set -e

echo "🚀 Starting Deployment for Parang Ops..."

# 1. Pull Kode Terbaru
echo "📥 Pulling latest code..."
git pull origin main

# 2. Update Backend
echo "⚙️ Building Backend..."
cd backend
npm install
npx prisma generate
npx prisma migrate deploy
npm run build
pm2 restart parang-ops-backend

# 3. Update Frontend
echo "🎨 Building Frontend..."
cd ../frontend
npm install
npm run build

# 4. Reload Nginx
echo "🌐 Reloading Nginx..."
sudo systemctl reload nginx

echo "✅ Parang Ops Redeployment Successful!"
```

Beri izin eksekusi script:
```bash
chmod +x deploy.sh
```

Untuk melakukan update di masa mendatang, cukup jalankan:
```bash
./deploy.sh
```

---

## 9. Monitoring & Diagnostic Tools

- **Status & Log Backend (PM2)**:
  ```bash
  pm2 status
  pm2 logs parang-ops-backend
  ```
- **Log Nginx Spesifik Parang Ops**:
  ```bash
  sudo tail -f /var/log/nginx/parang-ops-error.log
  ```
- **Cek Status Semua Site Nginx**:
  ```bash
  sudo nginx -T | grep "server_name"
  ```

---

## Checklist Ringkasan Deployment (Multi-Project)

- [x] Pengecekan ketersediaan Port `4000` (atau penyesuaian port alternatif)
- [x] Repository di-clone ke `/var/www/parang-ops` dengan kepemilikan user `deploy`
- [x] Database `parang_ops` & user PostgreSQL terbuat (berdampingan dengan MySQL jika ada)
- [x] File `.env` backend terkonfigurasi di `/var/www/parang-ops/backend/.env`
- [x] `npx prisma migrate deploy` dan `npm run build` backend sukses
- [x] Process PM2 `parang-ops-backend` aktif di bawah user `deploy`
- [x] Frontend ter-build ke `/var/www/parang-ops/frontend/dist`
- [x] Nginx Virtual Host `/etc/nginx/sites-available/parang-ops` aktif & tersymlink tanpa merusak site lain
- [x] Sertifikat SSL Certbot terpasang untuk domain `ops.domainanda.com`
- [x] Script `./deploy.sh` teruji dan siap dipakai untuk maintenance
