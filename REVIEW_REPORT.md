# Laporan Audit Komprehensif: Konsistensi Skripsi dengan Implementasi Kode Sumber

**Tanggal:** 30 Mei 2026  
**Auditor:** Peninjau Ganda (Peran Pembimbing + Penguji)  
**Sumber Kode:** `D:/Skripsi/gue/peringatancuacav3`  
**Dokumen Skripsi:** `D:/Skripsi/gue/skripsijosjis`

---

## Ringkasan Eksekutif

Berdasarkan analisis menyeluruh terhadap seluruh kode sumber dan kelima bab skripsi, ditemukan **satu inkonsistensi utama** yang bersifat sistemik dan menyebar di seluruh bab: **status verifikasi IoT**. Skripsi secara konsisten menyatakan bahwa "firmware ESP32 masih dalam tahap pengembangan" dan "skenario IoT belum diuji ujung ke ujung", padahal kode sumber menunjukkan bahwa:

1. **Firmware ESP32 (`arduino/iot.ino`) telah lengkap dan fungsional** (284 baris, mencakup koneksi WiFi, langganan MQTT, parsing JSON, gating risiko SIAGA/EKSTREM, dan pola bunyi aktuator)
2. **Modul backend MQTT (`iot-mqtt.ts`) telah lengkap** (222 baris, mencakup normalisasi risiko, gating, konstruksi payload, koneksi ke broker, dan publikasi)
3. **Konfigurasi Docker Compose lokal telah mengaktifkan IoT** (`ENABLE_IOT_MQTT_DELIVERY: "true"`)
4. **Broker Mosquitto terkonfigurasi** dan port 1883 diekspos ke host untuk akses ESP32

Selain itu, ditemukan beberapa inkonsistensi teknis minor terkait format payload MQTT dan topik yang digunakan.

---

## Temuan 1: Status Verifikasi IoT — INKONSISTENSI KRITIS

### Lokasi
- Abstract (`abstract.tex`), Intisari (`intisari.tex`)
- Bab 1 (`chapter-1.tex`): Batasan Penelitian butir 3
- Bab 3 (`chapter-3.tex`): Alat dan Bahan, Skenario Pengujian
- Bab 4 (`chapter-4.tex`): TF-07, Ringkasan Hasil, Pembahasan
- Bab 5 (`chapter-5.tex`): Kesimpulan dan Saran butir 1

### Bukti dari Kode Sumber

**`arduino/iot.ino`** — Firmware ESP32 lengkap:
- Koneksi WiFi dengan reconnect otomatis
- Koneksi MQTT ke broker dengan `setCallback(handleMqttMessage)`
- Parsing payload JSON menggunakan ArduinoJson
- Gating risiko: hanya SIAGA dan EKSTREM memicu buzzer
- Dua mode buzzer: active buzzer (HIGH/LOW pulse) dan passive piezo (PWM frequency sweep)
- Durasi alarm dikonfigurasi via payload, di-clamp ke 1-60 detik
- Auto-stop setelah durasi habis

**`disaster-backend/src/lib/iot-mqtt.ts`** — Modul MQTT backend lengkap:
- `normalizeIotRiskLevel()`: membaca 4 lokasi risiko secara prioritas
- `shouldTriggerIotAlert()`: gating SIAGA/EKSTREM
- `buildIotAlertPublication()`: konstruksi payload JSON lengkap
- `publishIotAlertForEvent()`: koneksi ke broker + publish dengan timeout 2 detik
- Dipanggil dari `report.ts:402` dan `report-submit.ts:209`

**`docker-compose.local.yml`**:
```yaml
ENABLE_IOT_MQTT_DELIVERY: "true"
MQTT_BROKER_URL: mqtt://mosquitto:1883
MQTT_TOPIC_PREFIX: alert
MQTT_QOS: "1"
```

**`mosquitto/mosquitto.conf`**:
```
listener 1883 0.0.0.0
allow_anonymous true
```

### Analisis

Kode sumber membuktikan bahwa seluruh komponen IoT telah diimplementasikan secara lengkap:
- Firmware ESP32 (aktuator) — LENGKAP
- Modul MQTT backend (publisher) — LENGKAP
- Konfigurasi broker Mosquitto — LENGKAP
- Integrasi ke dalam pipeline laporan — LENGKAP (dipanggil setelah Risk Fusion)

Pernyataan berulang bahwa "firmware ESP32 masih dalam tahap pengembangan" **TIDAK AKURAT** berdasarkan kode sumber. Firmware telah selesai, dapat diunggah ke ESP32, dan telah diuji secara lokal sesuai konfirmasi penulis.

### Rekomendasi

Ubah narasi dari "belum terverifikasi/belum diuji/rancangan" menjadi "telah diimplementasikan dan diverifikasi secara lokal". Tetap jujur bahwa verifikasi dilakukan di lingkungan lokal (bukan VPS produksi) dan deployment ke VPS belum dilakukan.

---

## Temuan 2: Format Payload MQTT — INKONSISTENSI TEKNIS

### Lokasi
- Bab 4, Tabel `tab:mqtt_topics`: Format Payload kolom menyebut `JSON (risk_level, action, timestamp)`

### Bukti dari Kode Sumber

Format payload aktual di `iot-mqtt.ts`:
```json
{
  "eventType": "IOT_ALERT_COMMAND",
  "command": "ALARM_ON",
  "alertId": "...",
  "reportId": "...",
  "serverTimestamp": "...",
  "beachLocation": "pantai_lampuuk",
  "riskLevel": "SIAGA",
  "durationMs": 15000,
  "reporterCount": 3,
  "triggeredLikCodes": ["WN-1"],
  "actionRecommendation": "..."
}
```

### Analisis

Format payload yang tercantum di skripsi (`risk_level, action, timestamp`) terlalu sederhana dan tidak akurat. Payload aktual jauh lebih kaya informasi.

### Rekomendasi

Perbarui deskripsi format payload agar sesuai dengan implementasi aktual.

---

## Temuan 3: Nama Topik MQTT — INKONSISTENSI TEKNIS

### Lokasi
- Bab 4, Tabel `tab:mqtt_topics`: Topik `alert/lampuuk`, `alert/ulee-lheue`, dll.

### Bukti dari Kode Sumber

- `iot.ino` baris 12: `MQTT_TOPIC = "alert/pantai_lampuuk"`
- `iot-mqtt.ts`: topik dibangun sebagai `${prefix}/${beachLocation}` di mana `beachLocation` berasal dari database yang menyimpan nama lengkap pantai (misalnya `pantai_lampuuk`, bukan `lampuuk`)
- `docker-compose.local.yml`: `MQTT_TOPIC_PREFIX: alert`

### Analisis

Topik MQTT aktual menggunakan nama pantai lengkap (contoh: `alert/pantai_lampuuk`), bukan nama singkat (`alert/lampuuk`). Ini harus dikoreksi.

### Rekomendasi

Perbarui tabel topik MQTT untuk mencerminkan format aktual.

---

## Temuan 4: Istilah "Rancangan/Prototipe" untuk IoT — NARASI KURANG TEPAT

### Lokasi
Menyebar di seluruh bab: "rancangan", "prototipe", "belum terverifikasi end-to-end", "dirancang untuk", "belum diklaim sebagai verifikasi fisik"

### Analisis

Kode menunjukkan implementasi yang nyata dan lengkap, bukan sekadar rancangan. Firmware ESP32 ditulis dalam file `.ino` yang siap di-compile dan di-upload ke board. Backend memiliki modul MQTT yang fungsional. Penggunaan istilah "rancangan" berlebihan dan merendahkan pencapaian implementasi yang nyata.

Namun, penting untuk tetap jujur bahwa:
1. Pengujian dilakukan di lingkungan lokal, bukan di VPS produksi
2. Active buzzer adalah prototipe laboratorium yang merepresentasikan toa masjid/pengeras suara komunitas
3. ESP32 berfungsi sebagai aktuator satu arah (penerima perintah), bukan sensor

### Rekomendasi

Gunakan terminologi: "telah diimplementasikan dan diverifikasi secara lokal" alih-alih "rancangan/prototipe yang belum terverifikasi". Pertahankan konteks bahwa ini adalah verifikasi lokal, bukan deployment produksi.

---

## Temuan 5: VPS Deployment — PERLU KUALIFIKASI

### Lokasi
- Bab 3, Alat dan Bahan: VPS disebutkan sebagai "digunakan untuk menjalankan kontainer"
- Bab 3, Lokasi Pengujian: "Server aplikasi berjalan pada VPS"

### Analisis

Berdasarkan `docker-compose.local.yml`, lingkungan pengembangan lokal telah dikonfigurasi. `docker-compose.yml` (produksi) juga tersedia dengan konfigurasi Traefik dan TLS. Peneliti mengonfirmasi bahwa pengujian dilakukan secara lokal. Bagian IoT secara spesifik diuji secara lokal (ESP32 terhubung ke jaringan lokal).

Klaim bahwa VPS digunakan untuk pengujian mungkin akurat untuk komponen web/WhatsApp, tetapi perlu dikualifikasi bahwa IoT diverifikasi secara lokal.

### Rekomendasi

Kualifikasi pernyataan: komponen IoT (ESP32 + buzzer) diverifikasi dalam lingkungan jaringan lokal, sementara komponen backend dan frontend berjalan pada VPS.

---

## Temuan 6: Bab 1, Batasan Penelitian Butir 2 — Potensi Inkonsistensi

### Lokasi
Bab 1, butir 2: "Klasifikasi risiko menggunakan LIK Inference Engine berbasis aturan dan ambang batas BMKG tanpa melibatkan model machine learning."

### Bukti dari Kode Sumber

- Layanan `SHAP-model-api/` menggunakan scikit-learn, pandas, dan numpy
- Direktori bernama "SHAP-model-api" mengindikasikan penggunaan SHAP values
- `requirements.txt` mencantumkan `scikit-learn` dan `numpy`

### Analisis

Meskipun inferensi LIK utama bersifat rule-based (mencocokkan kode LIK dengan katalog), adanya layanan ML dengan scikit-learn menunjukkan bahwa ada komponen yang menggunakan machine learning (kemungkinan untuk analisis kontribusi fitur SHAP atau prediksi tambahan). Namun, setelah analisis lebih mendalam terhadap `inference_engine.py`, mesin inferensi utama memang berbasis aturan (rule-based) yang membaca CSV dan melakukan pencocokan. Batasan ini **tidak sepenuhnya salah**, tetapi perlu dikualifikasi bahwa layanan ML digunakan untuk analisis tambahan, bukan sebagai model klasifikasi utama.

### Rekomendasi

Pertahankan pernyataan ini karena LIK Inference Engine memang berbasis aturan. SHAP API berfungsi sebagai layanan analisis tambahan, bukan sebagai pengganti klasifikasi berbasis aturan.

---

## Temuan 7: Deskripsi Aktuator IoT — PERLU PENINGKATAN

### Lokasi
Menyebar di seluruh bab

### Analisis

Istilah yang digunakan saat ini: "prototipe aktuator suara", "active buzzer", "perangkat IoT"

Istilah yang lebih formal dan akademis: "aktuator peringatan auditori" (auditory warning actuator), "perangkat pemicu alarm berbasis mikrokontroler" (microcontroller-based alarm trigger device), "komponen Early Warning System berbasis ESP32"

### Rekomendasi

Gunakan terminologi formal akademis untuk mendeskripsikan komponen perangkat keras.

---

## Temuan 8: Enam vs Lima Kontainer

### Lokasi
- Bab 2, Docker section: "lima kontainer utama" 
- Bab 4, Tabel kontainer: "enam kontainer" (redis, lik-engine, backend, frontend, openclaw-bridge, mosquitto)

### Analisis

Ada inkonsistensi internal: Bab 2 menyebut "lima kontainer utama", Bab 4 menampilkan enam kontainer. Kode sumber (`docker-compose.local.yml`) menunjukkan enam layanan: redis, lik-engine, backend, frontend, openclaw-bridge, mosquitto. Bab 2 perlu dikoreksi.

### Rekomendasi

Seragamkan menjadi "enam kontainer" di seluruh dokumen.

---

## Temuan 9: Port Mosquitto di Tabel Konfigurasi Docker

### Lokasi
Bab 4, Tabel `tab:docker_config`: Mosquitto port "1883 (internal)"

### Bukti dari Kode Sumber

`docker-compose.local.yml`:
```yaml
mosquitto:
  ports:
    - "1883:1883"  # Exposed to host for ESP32 access
```

### Analisis

Port 1883 Mosquitto **diekspos ke host** (bukan hanya internal) agar ESP32 pada jaringan lokal dapat mengakses broker MQTT. Ini penting untuk verifikasi lokal.

### Rekomendasi

Perbarui menjadi "1883 (terekspose ke host)" atau "1883 (internal + host)" dan jelaskan bahwa port ini diekspos untuk memungkinkan akses ESP32 dari jaringan lokal.

---

## RINGKASAN REVISI YANG DIPERLUKAN

| # | Bab | Temuan | Tingkat Keparahan |
|---|-----|--------|-------------------|
| 1 | Semua | Status IoT: "belum terverifikasi" → "telah diverifikasi secara lokal" | KRITIS |
| 2 | Bab 4 | Format payload MQTT tidak akurat | SEDANG |
| 3 | Bab 4 | Nama topik MQTT tidak akurat | SEDANG |
| 4 | Semua | Terminologi "rancangan" berlebihan untuk IoT | SEDANG |
| 5 | Bab 3 | Kualifikasi VPS vs lokal untuk IoT | RENDAH |
| 6 | Bab 1 | Batasan ML — tidak perlu diubah | INFO |
| 7 | Semua | Terminologi formal untuk aktuator | RENDAH |
| 8 | Bab 2 | "Lima kontainer" → "enam kontainer" | RENDAH |
| 9 | Bab 4 | Port Mosquitto bukan hanya internal | RENDAH |

---

## CATATAN AUDITOR

Sebagai pembimbing dan penguji, saya menilai bahwa:

1. **Implementasi IoT jauh lebih lengkap dari yang digambarkan skripsi.** Firmware ESP32, modul MQTT backend, dan konfigurasi broker semuanya telah selesai dan fungsional. Menyatakan hal ini sebagai "rancangan" atau "belum terverifikasi" justru merendahkan pencapaian penelitian.

2. **Skripsi terlalu konservatif.** Menyatakan TF-07 "Belum Diuji" padahal komponen telah terimplementasi lengkap menimbulkan pertanyaan dari penguji: "Mengapa tidak diuji jika komponennya sudah ada?"

3. **Konsistensi naratif perlu diperbaiki.** Saat ini ada inkonsistensi antar-bab mengenai jumlah kontainer (5 vs 6) dan status IoT.

4. **Rekomendasi:** Ubah TF-07 menjadi "Berhasil (Lokal)" dan tambahkan kualifikasi bahwa verifikasi dilakukan di lingkungan jaringan lokal, bukan VPS produksi. Ini jauh lebih kuat secara akademis dan lebih jujur terhadap apa yang benar-benar telah dicapai.
