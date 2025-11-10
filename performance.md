# 🚀 Performance Testing Guide

Panduan ini menjelaskan cara melakukan **performance test setelah deploy website atau API**, untuk memastikan sistem tetap cepat, stabil, dan efisien di lingkungan production.

---

## 🧭 Tujuan
Performance test dilakukan untuk:

- Mengukur **response time**, **throughput**, dan **stabilitas** sistem.
- Menemukan **bottleneck** pada kode, database, atau server.
- Memastikan **kapasitas sistem** mampu menangani jumlah user yang ditargetkan.
- Menjaga **kualitas layanan** setelah update atau deploy baru.

---

## ⚙️ Persiapan Awal

### 1. Tentukan Target Uji
Daftar endpoint atau halaman yang ingin diuji:

| Jenis | Contoh URL |
|--------|-------------|
| Frontend | https://example.com |
| API | https://api.example.com/api/login |
| API | https://api.example.com/api/tickets |

### 2. Pastikan Environment Production Siap
- Gunakan build produksi (`npm run build`, `php artisan optimize`).
- Cache & opcache sudah aktif.
- Database sudah dioptimasi dan memiliki index yang relevan.
- Server metric monitoring aktif (Netdata, htop, dll).

---

## 🧩 Jenis Pengujian

| Jenis Test | Tujuan | Tools |
|-------------|---------|-------|
| **Load Test** | Simulasi beban user normal | k6, JMeter |
| **Stress Test** | Uji batas maksimal kapasitas | k6, Locust |
| **Smoke Test** | Uji cepat apakah sistem masih jalan | curl, Postman |
| **Frontend Performance** | Analisis rendering & loading UI | Lighthouse |

---

## ⚡ Pengujian Frontend (Website)

### Menggunakan **Google Lighthouse**

#### Langkah:
1. Buka website di Chrome.
2. Tekan **F12 → Tab "Lighthouse" → Generate report**.
3. Perhatikan metrik berikut:
   - **FCP** (First Contentful Paint): < 1.8s
   - **LCP** (Largest Contentful Paint): < 2.5s
   - **TTI** (Time To Interactive): < 3s
   - **TBT** (Total Blocking Time): < 300ms

# 📊 Penjelasan Metrik Performance Website (Lighthouse)

---

## 🟢 1. FCP — First Contentful Paint (< 1.8s)

**Artinya:** waktu sejak halaman mulai dimuat hingga elemen pertama (teks, gambar, SVG, dsb) muncul di layar.  
➡️ Ini menunjukkan seberapa cepat pengguna *melihat sesuatu* setelah membuka halaman.

**🎯 Target ideal:** kurang dari **1.8 detik**.  

**🚨 Jika lambat:** biasanya disebabkan oleh:
- Banyak file **CSS/JS besar** yang belum dimuat.
- Tidak pakai **cache browser** atau **CDN**.
- **Gambar tidak dioptimasi**.

**🛠️ Optimasi umum:**
- Aktifkan **HTTP caching**.
- Kompres gambar & minify CSS/JS.
- Gunakan **lazy loading** untuk gambar.

---

## 🟡 2. LCP — Largest Contentful Paint (< 2.5s)

**Artinya:** waktu hingga *elemen terbesar* di layar (biasanya banner, hero image, atau judul besar) selesai dirender sepenuhnya.  
➡️ Ini mencerminkan kecepatan *halaman utama terlihat penuh oleh user.*

**🎯 Target ideal:** kurang dari **2.5 detik**.  

**🚨 Jika lambat:** penyebabnya bisa:
- **Gambar utama terlalu besar.**
- **Server lambat merespons** (TTFB tinggi).
- **CSS render-blocking** di awal load.

**🛠️ Optimasi umum:**
- Gunakan **image optimization** (format WebP, ukuran responsif).
- Terapkan **server-side rendering (SSR)** atau **prerendering.**
- Pastikan **Critical CSS** dimuat lebih dulu.

---

## 🟠 3. TTI — Time To Interactive (< 3s)

**Artinya:** waktu hingga halaman *benar-benar interaktif* — bukan cuma tampil, tapi juga siap menerima klik, scroll, input, dll.  
➡️ Kalau user bisa klik tombol tapi belum merespons, artinya TTI belum tercapai.

**🎯 Target ideal:** kurang dari **3 detik**.  

**🚨 Jika lambat:** karena terlalu banyak JavaScript yang di-load di awal.

**🛠️ Optimasi umum:**
- Gunakan **code splitting** untuk memisah bundle besar.
- Tunda load script non-esensial (`defer` / `async`).
- Kurangi library berat (misalnya ganti **moment.js → dayjs**).

---

## 🔴 4. TBT — Total Blocking Time (< 300ms)

**Artinya:** total waktu antara FCP dan TTI di mana *main thread browser terblokir* oleh JavaScript berat.  
➡️ Ini menunjukkan seberapa banyak kode yang membuat browser “freeze” saat memproses halaman.

**🎯 Target ideal:** kurang dari **300 milidetik**.  

**🚨 Jika tinggi:** user akan merasa halaman “laggy” atau macet.

**🛠️ Optimasi umum:**
- Kurangi **JavaScript berat**.
- Pindahkan logika berat ke **Web Worker**.
- Gunakan **tree-shaking** saat build (misalnya di Vite/Webpack).

---

## 📋 Ringkasan

| Metrik | Fokus | Target Ideal | Dampak Jika Lambat |
|--------|--------|---------------|---------------------|
| **FCP** | Elemen pertama muncul | < 1.8s | Halaman terlihat kosong terlalu lama |
| **LCP** | Elemen terbesar tampil penuh | < 2.5s | User merasa halaman lambat dimuat |
| **TTI** | Halaman siap diklik & interaktif | < 3s | Tombol bisa diklik tapi tak respons |
| **TBT** | Waktu main thread terblokir JS | < 300ms | Animasi & input terasa macet |

---

## ⚙️ Pengujian Backend (API)

Gunakan tool **k6** untuk simulasi banyak user sekaligus.

### Instalasi
```bash
sudo apt install k6 -y
```

### Buat file `load-test.js`
```js
import http from "k6/http";
import { sleep, check } from "k6";

export let options = {
  vus: 50,          // jumlah virtual user
  duration: "30s",  // durasi test
};

export default function () {
  let res = http.get("https://api.example.com/api/tickets");

  check(res, {
    "status 200": (r) => r.status === 200,
    "response < 500ms": (r) => r.timings.duration < 500,
  });

  sleep(1);
}
```

### Jalankan Test
```bash
k6 run load-test.js
```

### Output
- Request per detik (RPS)
- Average response time
- Error rate
- p(90), p(95) latency metrics

---

## 🧮 Pengujian Database

Gunakan **slow query log** MySQL untuk mendeteksi query lambat.

### Aktifkan slow query log:
```sql
SET GLOBAL slow_query_log = 1;
SET GLOBAL long_query_time = 1;
```

Cek hasil di:
```
/var/lib/mysql/hostname-slow.log
```

Tambahkan index untuk query yang sering muncul di log ini.

---

## 📊 Monitoring Server

Selama test, pantau resource server dengan tool berikut:

### CPU & Memory
```bash
htop
```

### Monitoring Realtime
```bash
netdata
```

Perhatikan:
- CPU < 80%
- RAM < 80%
- Disk I/O tidak penuh
- Network latency rendah

---

## 📈 Analisis & Evaluasi

| Parameter | Ideal | Tindakan Jika Tidak Ideal |
|------------|--------|---------------------------|
| Avg Response Time | < 500 ms | Optimasi kode atau query |
| Error Rate | < 1% | Cek log & scaling server |
| CPU Usage | < 80% | Tambah instance / caching |
| Memory Usage | < 80% | Optimasi database / Redis |

---

## 🧾 Kesimpulan

Performance test penting dilakukan **setelah setiap deployment besar** untuk memastikan:
- Aplikasi tetap cepat dan responsif.
- Infrastruktur server mampu menangani traffic nyata.
- Performa tetap konsisten seiring bertambahnya data & user.

---

### 📚 Rekomendasi Tools Tambahan
- [k6.io](https://k6.io/docs/) — Load testing modern
- [Google Lighthouse](https://developers.google.com/web/tools/lighthouse)
- [Netdata](https://www.netdata.cloud/) — Monitoring real-time
- [JMeter](https://jmeter.apache.org/) — Performance testing klasik

---

> 💡 **Tips:** Simpan hasil test tiap versi release (`v1.0`, `v1.1`, dst) untuk melihat peningkatan performa antar versi.
