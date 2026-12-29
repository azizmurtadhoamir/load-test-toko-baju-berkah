# 🚀 Web Performance & Load Testing — Toko Baju Berkah

Proyek ini adalah simulasi **HTTP Load & Stress Testing** pada lingkungan pengujian lokal menggunakan **Grafana k6** dan **Python HTTP Server**. Tujuannya adalah mengukur batas kapasitas server, memantau *latency* serta *error rate*, dan membandingkan performa antara halaman web statis sederhana dengan halaman *landing page* e-commerce (**Toko Baju Berkah**).

> **Catatan:** Seluruh pengujian dilakukan di lingkungan lokal untuk tujuan pembelajaran dan portofolio *Cloud Engineering / Performance Testing*.

---

## 🛠️ Tech Stack & Tools
* **Target Web:** HTML, CSS, JavaScript (`index.html` — Toko Baju Berkah)
* **Local Server:** Python (`http.server`)
* **Load Testing Tool:** [Grafana k6](https://k6.io/)
* **Reporting:** k6 Built-in Web Dashboard & HTML Export (`report.html`)
* **Editor & Terminal:** Visual Studio Code

---

## 📂 Struktur Proyek
```text
load-test-web/
├── index.html      # Halaman e-commerce Toko Baju Berkah
├── test.js         # Skrip konfigurasi load testing k6
├── report.html     # Laporan grafik interaktif hasil pengujian k6
└── README.md       # Dokumentasi proyek
```

---

## ⚙️ Skenario Pengujian (`test.js`)
Pengujian menggunakan metode **Ramping Stages** (40 detik total) dan **Thresholds Otomatis** standar industri:
* **Stages:**
  * `0–10s`: Pemanasan (*ramp-up*) ke 10 Virtual Users (VU)
  * `10–30s`: Beban puncak ke 50 VU
  * `30–40s`: Pemulihan (*cool-down*) ke 0 VU
* **Thresholds (Kriteria Lulus):**
  * `http_req_failed`: `< 1%`
  * `http_req_duration`: `p(95) < 50 ms`
* **Checks:** Memastikan seluruh respons server bernilai HTTP `200 OK`

---

## 📊 Hasil Benchmarking

### 1. Stress Test Tanpa Jeda (100 VU, 20 detik — Halaman Teks Polos)
| Metrik | Hasil |
| :--- | :--- |
| Total Request (`http_reqs`) | 130.164 (~6.504,36 RPS) |
| Error Rate (`http_req_failed`) | 88,38% (115.048 gagal) |
| Latency Rata-rata (`avg`) | 1,33 ms (sukses: 11,48 ms) |
| Latency `p(95)` | 11,85 ms (sukses: 16,3 ms) |
| Data Diterima (`data_received`) | 3,6 MB (181 kB/s) |

### 2. Perbandingan Ramping Stages (50 VU, 40 detik)
| Metrik | Halaman Teks Polos | Toko Baju Berkah (`index.html`) |
| :--- | :--- | :--- |
| Total Request (`http_reqs`) | 1.801 (~44,60 RPS) | 1.799 (~44,47 RPS) |
| Error Rate (`http_req_failed`) | 0,00% (0 gagal) | 0,05% (1 gagal) |
| Latency Rata-rata (`avg`) | 2,72 ms | 3,38 ms |
| Latency `p(95)` | 4,57 ms | 5,45 ms |
| Latency Maksimal (`max`) | 14,25 ms | 71,07 ms |
| Data Diterima (`data_received`) | 432 kB (11 kB/s) | 7,4 MB (184 kB/s) |
| Status Threshold | **PASS** | **PASS** |

### 💡 Insight Utama
* **Dampak Traffic Spike:** Menghajar server Python tunggal dengan 100 VU secara instan tanpa jeda langsung menyebabkan kegagalan ekstrem (**88,38%**). Penggunaan *ramping stages* dan *sleep* membantu server tetap stabil.
* **Dampak Ukuran Payload:** Saat halaman berubah dari teks polos ke *e-commerce* (**Toko Baju Berkah**), total data yang dikirim melonjak ~17x lipat (dari **432 kB** menjadi **7,4 MB**), yang memicu kenaikan *max latency* dari **14,25 ms** ke **71,07 ms** serta munculnya 1 permintaan gagal (0,05%).

---

## ▶️ Cara Menjalankan

1. **Jalankan server lokal (Terminal 1):**
   ```powershell
   cd load-test-web
   python -m http.server 8000
   ```

2. **Jalankan pengujian k6 (Terminal 2):**
   ```powershell
   cd load-test-web
   $env:K6_WEB_DASHBOARD="true"; $env:K6_WEB_DASHBOARD_EXPORT="report.html"; k6 run test.js
   ```

---

## 👤 Penulis
**Aziz Murtadho Amir**  
Mahasiswa Teknik Komputer, FILKOM Universitas Brawijaya