# Stop Slop Skripsi

Panduan ini mengadaptasi `stop-slop` untuk penyuntingan skripsi berbahasa
Indonesia. Tujuannya bukan membuat tulisan populer, melainkan membuat prosa
akademik lebih jelas, hemat, dan konsisten dengan konteks skripsi ini:
sistem peringatan dini pesisir berbasis LIK, BMKG, WhatsApp, aplikasi web,
dan IoT.

## Hierarki Acuan

Gunakan urutan berikut saat menyunting:

1. `EYD.md` untuk ejaan, tanda baca, kapitalisasi, huruf miring, kata depan,
   imbuhan, bentuk terikat, angka, dan singkatan.
2. `KBBI.md` untuk bentuk baku, makna lema, pasangan kata dengan preposisi,
   dan padanan istilah Indonesia.
3. Panduan ini untuk memangkas gaya yang bertele-tele, generik, atau terasa
   seperti keluaran AI.

Jika panduan ini bertentangan dengan `EYD.md` atau `KBBI.md`, ikuti
`EYD.md` dan `KBBI.md`.

## Prinsip Utama

- Utamakan ketepatan klaim. Jangan membuat hasil terdengar lebih kuat daripada
  bukti di Bab III, Bab IV, dan Bab V.
- Tulis langsung ke substansi. Hapus pembuka yang hanya mengantar pembaca ke
  kalimat inti.
- Pakai istilah yang konsisten. Jangan mencampur beberapa padanan untuk konsep
  yang sama tanpa alasan.
- Pertahankan ragam akademik. Kalimat pasif boleh dipakai bila proses atau
  objek penelitian lebih penting daripada pelaku.
- Tandai istilah asing dengan `\textit{...}` jika belum diserap atau belum
  dipilih sebagai istilah Indonesia.
- Periksa KBBI ketika ragu terhadap bentuk baku, imbuhan, atau padanan teknis.

## Frasa yang Perlu Dipangkas

Hapus atau ganti frasa berikut bila tidak menambah informasi.

| Hindari | Lebih baik |
| --- | --- |
| pada dasarnya | hapus, langsung ke inti |
| dapat dikatakan bahwa | hapus |
| perlu diketahui bahwa | hapus |
| hal ini menunjukkan bahwa | gunakan hanya bila diikuti bukti spesifik |
| sangat penting | penting, atau sebutkan dampaknya |
| sangat diperlukan | diperlukan, atau sebutkan alasannya |
| secara signifikan | gunakan hanya bila ada uji/statistik |
| dalam rangka | untuk |
| guna | untuk |
| via | melalui |
| dimana | di mana, atau susun ulang kalimat |
| yang mana | yang, atau susun ulang kalimat |

Contoh:

Sebelum:
> Pada dasarnya, sistem ini sangat penting untuk meningkatkan kualitas
> peringatan dini bagi nelayan.

Sesudah:
> Sistem ini menghubungkan laporan nelayan, data BMKG, dan diseminasi
> peringatan dalam satu alur.

## Struktur Kalimat yang Perlu Dihindari

### Pengantar kosong

Hindari kalimat yang hanya mengumumkan isi paragraf.

Sebelum:
> Bagian ini akan membahas mengenai implementasi integrasi data BMKG.

Sesudah:
> Integrasi data BMKG dilakukan melalui pengambilan data prakiraan cuaca
> dari BMKG Open Data API.

### Klaim besar tanpa bukti

Jangan menulis klaim umum tanpa batasan.

Sebelum:
> Sistem ini mampu menjangkau seluruh nelayan pesisir.

Sesudah:
> Sistem ini menyediakan tiga saluran diseminasi, yaitu aplikasi web,
> WhatsApp, dan rancangan IoT berbasis MQTT. Pengujian ujung ke ujung baru
> membuktikan saluran web dan WhatsApp.

### Kontras buatan

Hindari pola "bukan X, melainkan Y" bila Y dapat langsung ditulis.

Sebelum:
> Sistem ini bukan hanya mengirimkan peringatan, melainkan juga
> mengintegrasikan LIK dan BMKG.

Sesudah:
> Sistem ini mengintegrasikan LIK dan BMKG sebelum mengirimkan peringatan.

### Repetisi "penelitian ini"

Gunakan "penelitian ini" saat subjeknya perlu ditegaskan. Jika muncul
berulang dalam satu paragraf, ganti dengan subjek yang lebih spesifik:
"sistem", "arsitektur", "pipeline", "verifikasi", atau nama komponen.

Sebelum:
> Penelitian ini mengembangkan sistem. Penelitian ini mengintegrasikan LIK.
> Penelitian ini melakukan verifikasi fungsional.

Sesudah:
> Penelitian ini mengembangkan sistem peringatan dini terintegrasi.
> Sistem tersebut mengintegrasikan LIK dan data BMKG, lalu diverifikasi
> melalui sembilan skenario fungsional.

## Aturan EYD yang Sering Relevan

- Kata depan `di`, `ke`, dan `dari` ditulis terpisah: `di lapangan`,
  `ke tabel`, `dari BMKG`.
- Imbuhan `di-`, `ke-`, `me-`, dan bentuk turunannya ditulis serangkai:
  `diuji`, `dikirim`, `mengirimkan`, `mengintegrasikan`.
- Bentuk terikat seperti `multi-`, `antar-`, `non-`, `pra-`, `pasca-`,
  dan `sub-` ditulis serangkai bila diikuti kata Indonesia:
  `multisaluran`, `multisumber`, `antarkomponen`, `nonteknis`,
  `pascapengujian`.
- Jika bentuk terikat diikuti huruf kapital atau istilah asing, gunakan tanda
  hubung sesuai `EYD.md`, misalnya `non-Indonesia`.
- Istilah asing ditulis miring: `\textit{backend}`, `\textit{frontend}`,
  `\textit{gateway}`, `\textit{snapshot}`, `\textit{pipeline}`.
- Nama diri, merek, lembaga, atau akronim resmi tidak perlu dimiringkan:
  BMKG, BNPB, WhatsApp, OpenClaw, Redis, Docker, Next.js, FastAPI.
- Jangan memulai kalimat dengan angka. Tulis "Sebanyak delapan dari sembilan
  skenario ..." bukan "8 dari 9 skenario ...".
- Hindari tanda pisah em. Gunakan koma, titik, atau tanda hubung sesuai
  fungsi ejaannya.

## Aturan KBBI dan Diksi Akademik

Periksa `KBBI.md` saat ragu terhadap bentuk baku. Untuk skripsi ini,
perhatikan pasangan berikut:

| Gunakan | Hindari |
| --- | --- |
| analisis | analisa |
| praktik | praktek |
| objek | obyek |
| risiko | resiko |
| frekuensi | frekwensi |
| kualitas | kwalitas |
| terdiri atas | terdiri dari |
| bergantung pada | tergantung dari |
| disebabkan oleh | dikarenakan oleh |

Gunakan padanan Indonesia bila sudah jelas dan tidak mengaburkan istilah
teknis. Jika padanan belum pasti, pertahankan istilah asing dan tulis miring.

## Istilah Proyek yang Direkomendasikan

| Konsep | Bentuk yang disarankan |
| --- | --- |
| early warning system | sistem peringatan dini |
| Local Indigenous Knowledge | pengetahuan lokal nelayan (`LIK` setelah definisi) |
| crowdsourced report | laporan `\textit{crowdsourced}` berbasis LIK |
| pipeline | alur, atau `\textit{pipeline}` bila menjadi istilah teknis |
| multi-channel | multisaluran |
| multi-source | multisumber |
| end-to-end | ujung ke ujung, atau `\textit{end-to-end}` bila merujuk skenario uji |
| real-time | waktu nyata, atau `\textit{real-time}` bila merujuk fitur teknis |
| threshold | ambang batas |
| rule-based | berbasis aturan |
| backend | `\textit{backend}` |
| frontend | `\textit{frontend}` |
| gateway | `\textit{gateway}` |
| snapshot | `\textit{snapshot}` jika merujuk data BMKG yang disimpan |
| broker | `\textit{broker}` |
| firmware | `\textit{firmware}` |

Pilih satu bentuk dan pakai konsisten dalam satu bab. Jika istilah Inggris
dipertahankan, miringkan dengan `\textit{...}`.

## Kalimat Pasif

Aturan `stop-slop` asli menolak kalimat pasif. Untuk skripsi ini, aturan
tersebut tidak diterapkan secara mutlak.

Gunakan kalimat pasif bila:

- proses lebih penting daripada pelaku;
- pelaku sudah jelas dari konteks;
- kalimat berada pada bagian metodologi atau hasil.

Contoh pasif yang wajar:
> Verifikasi fungsional dilakukan melalui sembilan skenario pengujian.

Gunakan kalimat aktif bila pelaku atau komponen perlu ditekankan:
> Risk Fusion Engine menggabungkan tingkat risiko LIK dan BMKG menggunakan
> logika OR dua sumber.

## Akurasi Klaim untuk Skripsi Ini

Ikuti batasan hasil berikut saat menyunting abstrak, intisari, Bab IV, dan
Bab V.

- Jangan menyatakan saluran IoT sudah terverifikasi ujung ke ujung.
- Tulis bahwa komponen MQTT dan `\textit{broker}` Mosquitto telah dirancang
  atau diimplementasikan, tetapi verifikasi perangkat ESP32 belum selesai.
- Tulis hasil pengujian sebagai "delapan dari sembilan skenario berhasil"
  bila merujuk hasil Bab IV.
- Jangan menyebut evaluasi kebergunaan, penerimaan pengguna, latensi
  kuantitatif, atau ketahanan sistem sebagai hasil yang sudah dilakukan.
- Jangan menyamakan LIK dengan model prediksi cuaca. LIK dipakai sebagai
  sinyal komunitas untuk klasifikasi risiko.

## Contoh Revisi Kontekstual

### Contoh 1: Memangkas klaim umum

Sebelum:
> Sistem ini sangat bermanfaat karena dapat memberikan peringatan yang lebih
> baik kepada semua masyarakat pesisir.

Sesudah:
> Sistem ini mengirimkan peringatan melalui aplikasi web dan WhatsApp, serta
> menyiapkan rancangan saluran IoT untuk pengeras suara lokal.

### Contoh 2: Menjaga batasan hasil IoT

Sebelum:
> Peringatan berhasil didistribusikan melalui web, WhatsApp, dan IoT.

Sesudah:
> Peringatan berhasil didistribusikan melalui web dan WhatsApp. Saluran IoT
> masih memerlukan verifikasi ujung ke ujung pada perangkat ESP32.

### Contoh 3: Mengganti pengantar kosong

Sebelum:
> Pada subbab ini akan dijelaskan mengenai hasil verifikasi fungsional sistem.

Sesudah:
> Verifikasi fungsional menguji penerimaan laporan, klasifikasi risiko, dan
> diseminasi peringatan.

### Contoh 4: Memperjelas subjek teknis

Sebelum:
> Setelah data diproses, hasil kemudian digunakan untuk menentukan peringatan.

Sesudah:
> Risk Fusion Engine menggunakan tingkat risiko LIK dan BMKG untuk menentukan
> status peringatan akhir.

### Contoh 5: Menyesuaikan bentuk EYD

Sebelum:
> Sistem melakukan diseminasi multi-saluran via WhatsApp dan dashboard web.

Sesudah:
> Sistem melakukan diseminasi multisaluran melalui WhatsApp dan dasbor web.

## Checklist Penyuntingan

Gunakan daftar ini sebelum menyatakan teks siap.

- Klaim hasil sesuai Bab IV dan Bab V.
- Istilah asing sudah dimiringkan atau diganti dengan padanan Indonesia yang
  jelas.
- Bentuk baku yang meragukan sudah diperiksa melalui `KBBI.md`.
- Kata depan dan imbuhan sudah sesuai `EYD.md`.
- Tidak ada pembuka kosong seperti "pada dasarnya" atau "dapat dikatakan
  bahwa".
- Tidak ada klaim besar tanpa bukti.
- Tidak ada penggunaan `via` untuk arti "melalui".
- Tidak ada angka di awal kalimat.
- Tidak ada tanda pisah em.
- Istilah proyek dipakai konsisten dalam satu bab.
