# KONTEN SLIDE PRESENTASI SKRIPSI

## Judul: Integrasi Layanan Peringatan Bencana Berbasis Pengetahuan Lokal bagi Nelayan Desa Pesisir

---

## SLIDE 1 — Title Slide
**Layout:** Title slide (sudah ada, jangan diubah)

Judul:
INTEGRASI LAYANAN PERINGATAN BENCANA BERBASIS PENGETAHUAN LOKAL BAGI NELAYAN DESA PESISIR

Nama: Dhimas Nurhanindya Putra (22/505433/TK/55309)
Dosen Pembimbing:
- Prof. Lukito Edi Nugroho, M. Sc., Ph. D.
- Ir. Azkario Rizky Pratama, S. T., M. Eng., Ph. D.

---

## SLIDE 2 — Alur Presentasi
**Layout:** Section header atau layout dengan 4 kolom

Alur Presentasi:
- 01 Pendahuluan (Latar Belakang, Rumusan Masalah, Tujuan, Batasan)
- 02 Dasar Teori (EWS, LIK, Fusi Informasi)
- 03 Metodologi & Implementasi (Arsitektur, Pipeline, Diseminasi)
- 04 Hasil & Kesimpulan (Pengujian, Kesimpulan, Saran)

---

## SLIDE 3 — Latar Belakang (1/2)
**Layout:** Title + body dengan bullet points

Judul: Latar Belakang
Subtitle: Pendahuluan

Isi:
- Indonesia merupakan salah satu negara dengan tingkat kerawanan bencana tertinggi di dunia — 5.400 kejadian bencana sepanjang 2023 (BNPB, 2023)
- Di pesisir Aceh, waktu tiba tsunami dari sumber gempa hingga pantai hanya berkisar 8–25 menit (Benazir, 2023)
- Kecepatan penyampaian informasi peringatan menjadi faktor kritis bagi keselamatan nelayan di laut
- BMKG menyediakan informasi resmi, namun prakiraan bersifat regional dan diterbitkan dalam interval tertentu — tidak selalu mencerminkan kondisi aktual di lapangan

---

## SLIDE 4 — Latar Belakang (2/2): Masalah Fragmentasi
**Layout:** Title + body

Judul: Identifikasi Masalah: Fragmentasi EWS
Subtitle: Pendahuluan

Isi:
- Pengetahuan lokal nelayan (LIK) bersifat observasional dan real-time, adopsi 100% — namun masih lisan dan terpisah dari sistem formal
- EWS berbasis ICT hanya diadopsi 70,8% dengan perceived benefit 60,4% (Fajrillah dkk., 2026)
- Sistem informasi terfragmentasi: LIK berjalan sendiri, BMKG berdiri sendiri, saluran komunikasi (WhatsApp, web, IoT) beroperasi terpisah
- Hanya 68,65% penduduk Indonesia memiliki telepon seluler dan 72,78% mengakses internet (BPS, 2024)
- Formalisasi LIK dari Fajrillah dkk. (2026) belum diintegrasikan ke pipeline sistem peringatan dini

---

## SLIDE 5 — Rumusan Masalah & Tujuan
**Layout:** Title + body dengan 2 kolom

Judul: Rumusan Masalah & Tujuan Penelitian

Kolom kiri — Rumusan Masalah:
1. Terfragmentasinya komponen EWS (pelaporan LIK, data BMKG, saluran diseminasi) yang berjalan terpisah tanpa alur terintegrasi
2. Belum terintegrasinya formalisasi LIK ke dalam pipeline klasifikasi risiko otomatis

Kolom kanan — Tujuan Penelitian:
1. Merancang arsitektur EWS terintegrasi: LIK + BMKG + diseminasi multisaluran dalam satu pipeline
2. Mengintegrasikan formalisasi LIK melalui LIK Inference Engine dan Risk Fusion Engine
3. Melakukan verifikasi fungsional terhadap pipeline EWS terintegrasi

---

## SLIDE 6 — Batasan Penelitian
**Layout:** Title + body dengan bullet points

Judul: Batasan Penelitian

Isi:
- Sistem berfungsi sebagai integrator informasi, bukan model prakiraan cuaca independen
- Klasifikasi risiko berbasis aturan (rule-based) tanpa machine learning
- Tiga saluran komunikasi: WhatsApp (OpenClaw), Web/PWA (Next.js), IoT (ESP32 + MQTT)
- Formalisasi LIK bersumber dari penelitian Fajrillah dkk. (2026)
- Studi kasus: 5 lokasi pantai di Aceh Besar dan D.I. Yogyakarta
- Evaluasi: verifikasi fungsionalitas pipeline

---

## SLIDE 7 — Konsep EWS & Formalisasi LIK
**Layout:** Title + body dengan 2 gambar

Judul: Sistem Peringatan Dini & Formalisasi LIK
Subtitle: Dasar Teori

Isi:
Kiri — EWS (4 komponen UNDRR):
- Pengetahuan risiko
- Pemantauan dan prakiraan
- Diseminasi peringatan
- Kapabilitas respons masyarakat

Kanan — Formalisasi LIK (3 tahap Fajrillah dkk.):
1. Akuisisi: wawancara semi-terstruktur dengan nelayan
2. Validasi: 7 parameter kepercayaan (Utilisation, Continuity, Duration, Frequency, Accuracy, Response, Combination)
3. Integrasi: penerjemahan LIK ke sistem EWS formal

Gambar: rantaikomponensistemperingatandiniundrr.png + proses_formalisasi_localknowledge.png

---

## SLIDE 8 — Arsitektur Sistem
**Layout:** Title + body dengan diagram besar

Judul: Arsitektur Sistem Peringatan Dini Terintegrasi
Subtitle: Metodologi & Implementasi

Isi:
4 Lapisan arsitektur:
- Lapisan Pengguna: Browser, Smartphone (WhatsApp)
- Lapisan Eksternal: BMKG API, OpenClaw Gateway, ESP32 IoT, LIK Engine (FastAPI)
- Lapisan Aplikasi: 6 kontainer Docker (Redis, LIK Engine, Backend Hono, Frontend Next.js, OpenClaw Bridge, Mosquitto MQTT) + Traefik reverse proxy
- Lapisan Data: SQLite (disaster.db)

Domain: samudraapp.id (frontend) + api.samudraapp.id (backend)

Gambar: diagram_arsitektur_sistem.png

---

## SLIDE 9 — Pipeline Klasifikasi Risiko
**Layout:** Title + body dengan diagram

Judul: Pipeline Klasifikasi Risiko
Subtitle: Metodologi & Implementasi

Isi:
Alur pipeline:
1. Nelayan kirim laporan via WhatsApp (!lapor) atau aplikasi web
2. Backend simpan laporan + snapshot BMKG
3. LIK Inference Engine: klasifikasi risiko berbasis aturan LIK
4. Risk Fusion Engine: fusi LIK + BMKG (logika OR-2-sumber)
5. Jika risiko tinggi → diseminasi ke 3 saluran

Gambar: pipeline_peringatan.png

---

## SLIDE 10 — LIK Inference Engine
**Layout:** Title + body dengan diagram

Judul: LIK Inference Engine
Subtitle: Metodologi & Implementasi

Isi:
4 tahap inferensi:
1. Trusted signs filter — saring kode LIK, hanya 10 tanda terpercaya (WN-1 s/d WN-13)
2. Kombinasi dengan peringatan aktif
3. Mekanisme eskalasi — mapping kode ke tingkat aksi (Berhati-hati / Siaga Penuh / Sesuaikan Jadwal)
4. Evaluasi profil komunitas — Actionable (Lampuuk, Lhoknga, Ulee Lheue) vs Low Actionable (Depok, Samas)

Gambar: diagramLIKInference.png

---

## SLIDE 11 — Risk Fusion Engine
**Layout:** Title + body dengan diagram

Judul: Risk Fusion Engine
Subtitle: Metodologi & Implementasi

Isi:
Fusi 2 sumber menggunakan logika OR:
- finalLevel = max(likLevel, bmkgLevel)
- Jika salah satu sumber menunjukkan risiko → peringatan dikonfirmasi

Tabel kombinasi:
| LIK | BMKG | Keputusan |
|-----|------|-----------|
| Risiko | Risiko | Konfirmasi (2/2) |
| Risiko | Aman | Konfirmasi (1/2) |
| Aman | Risiko | Konfirmasi (1/2) |
| Aman | Aman | Tolak (0/2) |

Gambar: flowriskfusion.png

---

## SLIDE 12 — Diseminasi Multisaluran
**Layout:** Title + body

Judul: Diseminasi Peringatan Multisaluran
Subtitle: Metodologi & Implementasi

Isi:
3 saluran keluaran:

1. Aplikasi Web (PWA)
   - SSE untuk real-time dashboard
   - Web Push API untuk notifikasi
   - Installable tanpa app store

2. WhatsApp (2 arah via OpenClaw)
   - Masukan: !lapor [pantai] [kondisi], !peringatan [pantai]
   - Keluaran: pesan peringatan ke grup nelayan
   - Async via Redis Streams

3. IoT (ESP32 + MQTT + Active Buzzer)
   - 5 topik MQTT untuk 5 pantai (QoS 1)
   - Gating: buzzer aktif hanya untuk risiko Siaga & Ekstrem
   - Representasi toa masjid/pengeras suara komunitas

Gambar: data_aurus_keluaran.png + topology_pubsubmqtt.png

---

## SLIDE 13 — Demo: Web App
**Layout:** Title + body dengan screenshot

Judul: Demo Aplikasi Web
Subtitle: Hasil

Isi:
Screenshot layout (pilih yang paling representatif):
- Formulir pelaporan: tf01-lapor-web-buka-formulir.png
- Pilih observasi: tf01-lapor-web-pilih-observasi.png
- Konfirmasi berhasil: tf01-lapor-web-berhasil.png
- Dashboard peringatan: tf05-dashboard-alert.png

---

## SLIDE 14 — Demo: WhatsApp & IoT
**Layout:** Title + body dengan screenshot

Judul: Demo WhatsApp & IoT
Subtitle: Hasil

Isi:
WhatsApp:
- Perintah !lapor → konfirmasi otomatis: tf02-wa-lapor-konfirmasi.png
- Format pesan peringatan: tf06-wa-alert-format.png
- Pesan terkirim ke grup: tf06-wa-alert-terkirim.png

IoT (ESP32 + Active Buzzer):
- Topik MQTT diterima
- Buzzer aktif untuk risiko Siaga/Ekstrem
- Berhasil diuji secara lokal

---

## SLIDE 15 — Hasil Pengujian
**Layout:** Title + body dengan tabel

Judul: Hasil Pengujian Fungsional
Subtitle: Hasil

Isi:
Tabel ringkasan (12 skenario):

| Kode | Aspek | Status |
|------|-------|--------|
| TF-01 | Laporan via Web | Berhasil |
| TF-02 | Laporan via WhatsApp | Berhasil |
| TF-03 | Pipeline LIK Inference | Berhasil |
| TF-04 | Pipeline Risk Fusion | Berhasil |
| TF-05 | Diseminasi Web | Berhasil |
| TF-06 | Diseminasi WhatsApp | Berhasil |
| TF-07 | Diseminasi IoT | Berhasil (Lokal) |
| TF-08 | Fungsionalitas PWA | Berhasil |
| TF-09 | End-to-End | Berhasil |
| TF-10 | Data tidak lengkap | Berhasil |
| TF-11 | Data tidak valid | Berhasil |
| TF-12 | Layanan eksternal down | Berhasil |

Seluruh 12 skenario: Berhasil
TF-09 (end-to-end): alur lengkap berjalan otomatis tanpa intervensi manual

---

## SLIDE 16 — Kesimpulan
**Layout:** Title + body

Judul: Kesimpulan

Isi:
1. Arsitektur EWS terintegrasi berhasil dirancang dalam 4 lapisan — menghubungkan pelaporan crowdsourced LIK, data BMKG, klasifikasi risiko, dan diseminasi multisaluran dalam satu pipeline

2. Formalisasi LIK dari Fajrillah dkk. (2026) berhasil dioperasionalkan melalui LIK Inference Engine (rule-based) dan Risk Fusion Engine (logika OR-2-sumber: max(likLevel, bmkgLevel))

3. Seluruh 12 skenario verifikasi fungsional berstatus Berhasil — pipeline berjalan otomatis dari pelaporan hingga diseminasi tanpa intervensi manual

4. WhatsApp dua arah berhasil diimplementasikan — nelayan dapat melaporkan kondisi dan menerima peringatan melalui satu platform yang sudah lazim digunakan

---

## SLIDE 17 — Saran
**Layout:** Title + body

Judul: Saran

Isi:
1. Deployment IoT ke VPS produksi (integrasi dengan toa masjid)
2. Pengukuran latensi kuantitatif per saluran
3. Evaluasi kualitas fusi dengan data BMKG aktif
4. Uji kebergunaan dengan nelayan sebagai pengguna akhir
5. Perluasan katalog LIK dengan studi lapangan lanjutan
6. Pengujian beban nyata (Redis, WhatsApp webhook, LIK Engine)

---

## SLIDE 18 — Penutup
**Layout:** Title slide atau layout kosong

Judul: Terima Kasih
Subtitle: Ada pertanyaan?


=====================================================
=====================================================

# APPENDIX (SLIDE HIDDEN — Untuk Pertanyaan Dosen)

=====================================================

## APPENDIX A1 — Detail Kontainer Docker
**Layout:** Title + tabel

Judul: Detail Kontainer Docker (Appendix)

| Kontainer | Image Basis | Port | Restart Policy |
|-----------|-------------|------|----------------|
| redis | redis:7-alpine | 6379 (internal) | unless-stopped |
| lik-engine | python:3.11-slim | 8000 (internal) | unless-stopped |
| backend | oven/bun:1 | 3000 (internal) | unless-stopped |
| frontend | node:20-alpine | 3000 (internal) | unless-stopped |
| openclaw-bridge | node:20-alpine | - | unless-stopped |
| mosquitto | eclipse-mosquitto:2 | 1883 (internal + host) | unless-stopped |

Traefik: reverse proxy HTTPS port 443, routing berdasarkan nama domain.

---

## APPENDIX A2 — Katalog LIK Lengkap
**Layout:** Title + tabel

Judul: Katalog LIK yang Terintegrasi (Appendix)

| Kode | Tanda Alam | Kategori | Rekomendasi Aksi |
|------|-----------|----------|-----------------|
| WN-1 | Awan turun | Awan | Siaga Penuh |
| WN-2 | Awan bergumpal | Awan | Berhati-hati |
| WN-3 | Kilat | Awan | Sesuaikan jadwal melaut |
| WN-4 | Ombak besar | Laut | Siaga Penuh |
| WN-5 | Lumba-lumba | Hewan | Berhati-hati |
| WN-6 | Burung camar | Hewan | Berhati-hati |
| WN-7 | Peralihan angin | Angin | Berhati-hati |
| WN-8 | Langit merah | Awan | Siaga Penuh |
| WN-9 | Bintang redup | Bintang | Sesuaikan jadwal melaut |
| WN-13 | Ikan naik | Hewan | Berhati-hati |

---

## APPENDIX A3 — Formalisasi Tripel LIK
**Layout:** Title + tabel

Judul: Formalisasi Tripel Atribut-Objek-Nilai (Appendix)

| Kode | Atribut | Objek | Nilai | Relasi |
|------|---------|-------|-------|--------|
| WN-1 | Cloud | Cloud Pattern | Descending Clusters | Single |
| WN-4 | Sea | Wave Height | Above Normal | Single |
| WN-6a | Animal | Bird Movement | Rush Flight | AND dengan WN-6b |
| WN-6b | Animal | Bird Sound | Loud Calls | AND dengan WN-6a |
| WN-7 | Wind | Wind Direction | Sudden Shift | Single |

---

## APPENDIX A4 — Threshold BMKG
**Layout:** Title + tabel

Judul: Threshold Labeling BMKG (Appendix)

| Parameter | Waspada | Siaga | Ekstrem |
|-----------|---------|-------|---------|
| Curah hujan (mm) | >20 | >50 | >100 |
| Kecepatan angin (km/jam) | >20 | >35 | >50 |
| Kelembapan relatif (%) | >85 | >90 | >95 |
| Tutupan awan (%) | >60 | >75 | >90 |

bmkgLevel = max(thresholdBMKG(B))

---

## APPENDIX A5 — Struktur Topik MQTT
**Layout:** Title + tabel

Judul: Struktur Topik MQTT (Appendix)

| Topik | QoS | Format Payload | Subscriber |
|-------|-----|---------------|------------|
| alert/pantai_lampuuk | 1 | JSON (command, riskLevel, durationMs, beachLocation) | ESP32 Buzzer Lampuuk |
| alert/pantai_ulee_lheue | 1 | JSON | ESP32 Buzzer Ulee Lheue |
| alert/pantai_lhoknga | 1 | JSON | ESP32 Buzzer Lhoknga |
| alert/pantai_depok | 1 | JSON | ESP32 Buzzer Depok |
| alert/pantai_samas | 1 | JSON | ESP32 Buzzer Samas |

---

## APPENDIX A6 — Perintah WhatsApp
**Layout:** Title + tabel

Judul: Spesifikasi Perintah WhatsApp (Appendix)

| Perintah | Format | Respons Sistem |
|----------|--------|---------------|
| !lapor | !lapor [pantai] [kondisi] | Konfirmasi penerimaan + ringkasan data tersimpan |
| !peringatan | !peringatan [pantai] | Daftar peringatan aktif 24 jam terakhir |

---

## APPENDIX A7 — Detail Pengujian per Skenario
**Layout:** Title + body panjang

Judul: Detail Hasil Pengujian per Skenario (Appendix)

TF-01: Endpoint GET /api/report/submit → HTTP 200, data tersimpan di tabel reports, snapshot BMKG tercatat
TF-02: Pesan !lapor diterima OpenClaw Bridge, diteruskan ke webhook, diproses command parser, data tersimpan
TF-03: FastAPI menghasilkan triggered_lik_codes (WN-1, WN-4) + action_recommendation, tersimpan di likInferences
TF-04: Risk Fusion mencatat agreement, activeSources, notes, tersimpan di riskFusionResults
TF-05: GET /api/alerts → HTTP 200, SSE mengirim event, Web Push API mengirim notifikasi
TF-06: Backend publish ke Redis Stream → OpenClaw Bridge konsumsi → pesan terkirim ke WhatsApp
TF-07: Backend publish ke MQTT → Mosquitto distribusi → ESP32 terima → buzzer aktif (lokal)
TF-08: Manifest valid, service worker aktif, installable di smartphone
TF-09: Alur end-to-end berjalan otomatis: laporan → LIK → fusion → diseminasi
TF-10: Data tidak lengkap → ditolak 400 + pesan deskriptif, tidak ada data tersimpan
TF-11: Data tidak valid → ditolak 400 + daftar pantai/format yang diharapkan
TF-12: LIK Engine down → sistem 500 tanpa crash, pulih otomatis setelah restart

---

## APPENDIX A8 — Pemetaan BMKG ke Pantai
**Layout:** Title + tabel

Judul: Pemetaan Kode adm4 BMKG ke Lokasi Pantai (Appendix)

| Lokasi Pantai | Kode adm4 | Wilayah |
|--------------|-----------|---------|
| Pantai Lampuuk | 11.02.05 | Aceh Besar |
| Pantai Ulee Lheue | 11.01.15 | Banda Aceh |
| Pantai Lhoknga | 11.02.05 | Aceh Besar |
| Pantai Depok | 34.02.11 | Bantul |
| Pantai Samas | 34.02.11 | Bantul |

---

## APPENDIX A9 — Profil Komunitas Pantai
**Layout:** Title + body

Judul: Profil Komunitas Pantai (Appendix)

Actionable:
- Pantai Lampuuk — tingkat interaksi bencana tinggi, frekuensi penggunaan LIK aktif
- Pantai Lhoknga — durasi penggunaan panjang, kombinasi LIK beragam
- Pantai Ulee Lheue — pengalaman bencana nyata, respons komunitas kuat

Low Actionable:
- Pantai Depok — frekuensi penggunaan lebih rendah
- Pantai Samas — kombinasi LIK lebih sedikit

---

## APPENDIX A10 — Perbandingan Penelitian Terdahulu
**Layout:** Title + tabel

Judul: Perbandingan dengan Penelitian Terdahulu (Appendix)

| Aspek | Fajrillah dkk. (2026) | Penelitian Ini |
|-------|----------------------|----------------|
| Fokus | Formalisasi LIK (Stage 1-2) | Implementasi teknis (Stage 3) |
| Pipeline | Kerangka konseptual | Implementasi operasional |
| LIK Engine | Tidak ada | LIK Inference Engine (rule-based) |
| Fusi Informasi | Tidak ada | Risk Fusion Engine (OR-2-sumber) |
| Diseminasi | Tidak ada | 3 saluran (Web, WhatsApp, IoT) |
| Evaluasi | Survei kualitatif | Verifikasi fungsional 12 skenario |

---

## APPENDIX A11 — Stack Teknologi Lengkap
**Layout:** Title + tabel

Judul: Stack Teknologi Lengkap (Appendix)

Backend: Hono 4 + Bun 1 (TypeScript)
Frontend: Next.js 16 + React (PWA)
Database: SQLite + Drizzle ORM
Queue/Cache: Redis 7 (Redis Streams)
LIK Engine: FastAPI + Python 3.11
WhatsApp: OpenClaw (self-hosted)
IoT: ESP32 + MQTT (Eclipse Mosquitto 2)
Containerization: Docker + Docker Compose
Reverse Proxy: Traefik 3
Maps: Leaflet 1.9.4
CSS: Tailwind CSS 4

---

## APPENDIX A12 — Mekanisme Notifikasi Web
**Layout:** Title + tabel

Judul: Mekanisme Notifikasi Aplikasi Web (Appendix)

| Mekanisme | Protokol | Kasus Penggunaan | Keterbatasan |
|-----------|----------|-----------------|-------------|
| SSE | HTTP long-polling | Pembaruan real-time saat browser aktif | Hanya saat browser terbuka |
| Web Push API | Web Push Protocol | Notifikasi meskipun browser tertutup | Perlu persetujuan user + VAPID key |
| REST Polling | HTTP GET | Akses sesuai permintaan | Tidak otomatis |

---

## GAMBAR YANG PERLU DI-INSERT KE SLIDE

### Slide Utama:
- Slide 7: rantaikomponensistemperingatandiniundrr.png, proses_formalisasi_localknowledge.png
- Slide 8: diagram_arsitektur_sistem.png
- Slide 9: pipeline_peringatan.png
- Slide 10: diagramLIKInference.png
- Slide 11: flowriskfusion.png
- Slide 12: data_aurus_keluaran.png, topology_pubsubmqtt.png
- Slide 13: tf01-lapor-web-*.png, tf05-dashboard-alert.png
- Slide 14: tf02-wa-lapor-konfirmasi.png, tf06-wa-alert-*.png

### Appendix:
- A13: tf08-pwa-smartphone.jpeg, tf08-pwa-homescreen-icon.jpeg
- A14: data_arus_masukan.png
