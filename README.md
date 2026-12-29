# SOC Hands-On #001 - "OPERASI MALAM"

| | |
|---|---|
| **Kode** | `SOC-HO-001` |
| **Durasi** | **7 hari kalender** dari tanggal rilis |
| **Metode** | Individual, hands-on di laptop masing-masing |
| **Status** | Wajib - prasyarat untuk seluruh assignment berikutnya |

> *"Dashboard menunjukkan angka. Angka bukan insight. Insight adalah apa yang Anda buktikan."*

---

## Latar Belakang

Kamis dini hari, tim NOC melaporkan dua anomali traffic dari dashboard network monitoring di lingkungan cloud kami:

**Anomali 1** - VM `web-frontend-03` (`10.20.30.11`):
Outbound HTTPS (TCP 443) ke IP publik asing, berulang secara periodik, ukuran payload konsisten. NOC melabelinya *"diduga komunikasi ke Tor exit node / C2 server"*.

**Anomali 2** - VM `batch-worker-07` (`10.20.30.12`):
Outbound traffic periodik setiap 30 detik ke IP internal monitoring. Alert engine memberikan **severity yang sama** pada kedua anomali, karena keduanya terdeteksi sebagai *"periodic outbound connection"*.

Laporan NOC berhenti di situ: *"Jam XXX ada traffic sebesar XXX MBps dari interface A ke interface B."*

**Itu bukan analisis, tetapi hanya pembacaan dashboard. Tugas Anda adalah mengisinya.**

Manajemen akan memberikan tiga pertanyaan:
1. Apakah ini insiden keamanan?
2. Ini terkait apa?
3. Apa yang harus kita lakukan sekarang?

---

## Tujuan Assignment

Setelah menyelesaikan assignment ini, Anda mampu:

1. **Mengubah alert menjadi hipotesis** - bukan narasi ulang dashboard
2. **Menganalisis traffic secara kuantitatif** - inter-arrival time, jitter, pola payload, arus data
3. **Memvalidasi hipotesis dengan bukti** - termasuk memverifikasi dugaan TOR terhadap sumber primer
4. **Membedakan beaconing C2 dari traffic periodik benign** - dan menjelaskan *kenapa* dengan angka
5. **Menerjemahkan temuan menjadi deteksi dan rekomendasi tindakan selanjutnya** - rule, containment, komunikasi ke manajemen

Semua orang mengerjakan hal yang sama, dengan parameter berbeda, dengan pcap yang berbeda. **Selesaikan dengan cara Anda sendiri.**

---

## Persyaratan Setup (Wajib, Bangun Sendiri Dari Nol)

**Setup sendiri di laptop Anda.**

### Spesifikasi minimum
- Laptop dengan minimum **4GB RAM** dan **20GB disk kosong**
- Hypervisor: VirtualBox / VMware Workstation / KVM - pilihan Anda
- 1 VM **Ubuntu 22.04/24.04** (2 vCPU, 4GB RAM, network NAT/Host-only)

### Tools yang wajib terinstall di VM
```
wireshark  tshark  zeek  suricata  tcpdump  python3  jq  curl  whois  dig
```

> ⚠️ **Bukti setup adalah bagian dari penilaian.** Saat awal pengerjaan, jalankan di VM Anda dan simpan outputnya:
> ```bash
> hostname && date -Is && tshark --version | head -1 && zeek --version && suricata --build-info | head -3
> ```
> File ini wajib ada di submission Anda. Artefak tanpa identitas mesin & timestamp = submission ditolak.

### Referensi yang boleh dipakai
- Dokumentasi resmi tools (Zeek docs, Suricata docs, tshark man page)
- RFC, Tor Project docs, write-up teknikal publik
- **AI boleh dipakai sebagai alat bantu eksplorasi. Tapi setiap perintah, script, dan kesimpulan harus Anda bisa jelaskan dan reproduksi sendiri - karena Anda akan di-viva.**

---

## Data

Anda akan menerima **1 file pcap privat** (didistribusikan per orang, bukan di repo publik):
- `traffic_<id_anda>.pcap` - capture ±2 jam dari SPAN port, berisi kedua anomali + noise lalu lintas normal
- Screenshot `alert_dashboard.png` - alert asli dari kasus
- `asset_inventory.csv` - inventory VM dan aplikasi resmi

> Setiap orang menerima pcap dengan **parameter berbeda** (IP, interval, jitter, ukuran payload). Menyalin jawaban orang lain = langsung terlihat. Mengerjakan punya orang lain = sama saja tidak mengerjakan.

---

## Tasks

### Task 1 - Triage & Hipotesis
Dari tiga sumber data (dashboard, pcap, inventory):
1. Tulis **minimum 3 hipotesis terpisah** untuk Anomali 1 yang *dapat diuji* (minimal: C2 beaconing, koneksi legit yang belum ter-inventory, koneksi via jaringan anonim/TOR)
2. Untuk tiap hipotesis, tulis: **data apa** yang dibutuhkan untuk membuktikan/menolaknya, dan **dari mana** datanya
3. Jelaskan: kenapa Anomali 1 dan Anomali 2 **tidak boleh** ditangani dengan asumsi yang sama?

*Deliverable: `01_triage.md`*

### Task 2 - Analisis Kuantitatif
Kerjakan hanya di VM Anda sendiri:
1. Ekstrak semua flow TCP ke CSV (tshark). Sertakan perintah lengkap yang Anda pakai
2. Hitung **inter-arrival time** tiap flow periodik: rata-rata, standar deviasi, min, max. Script yang Anda pakai wajib disertakan
3. Bandingkan kedua anomali: mana yang menunjukkan **jitter** (variasi acak - khas beaconing) vs **interval presisi** (kali ke agent heartbeat)? Tunjukkan dengan angka
4. Cek TLS handshake Anomali 1 lewat Zeek `ssl.log`: JA3 tersedia atau tidak? Apa implikasinya?
5. Analisis payload: konsisten atau tidak? Arus data dominan ke mana?

*Deliverable: `02_flows.csv`, `02_jitter_analysis.py` + output, folder `02_zeek_logs/`, `02_analisis.md`*

### Task 3 - Validasi Hipotesis
1. Verifikasi IP tujuan Anomali 1 terhadap **Tor Project Bulk Exit List** - saat Anda mengerjakan, bukan dari artikel/blog:
   ```bash
   curl -s https://check.torproject.org/torbulkexitlist -o 03_torlist_$(date +%Y%m%d).txt
   grep -c "<IP_TUJUAN>" 03_torlist_*.txt || echo "NOT a Tor exit node"
   ```
   Simpan output + timestamp
2. OSINT pada IP tujuan: ASN, reverse DNS, reputasi (ThreatFox / AbuseIPDB / sejenisnya) - screenshot + timestamp
3. Cross-check internal: apakah VM itu punya alasan bisnis connect ke ASN tersebut? (bandingkan dengan `asset_inventory.csv`)
4. Kesimpulan per hipotesis: **TERBUKTI / TERTOLAK / BELUM CUKUP BUKTI** - dengan bukti di tiap barisnya. Frasa "kemungkinan besar" tanpa bukti = dianggap belum dikerjakan.

*Deliverable: `03_tor_check.txt`, folder `03_osint/`, `03_validasi.md`*

### Task 4 - Deteksi
1. Tulis **satu rule Suricata** yang mendeteksi pola Anomali 1 - **boleh hardcode IP**
2. Uji rule terhadap pcap Anda: rule harus **fire pada Anomali 1 dan TIDAK fire pada Anomali 2**
3. Pertanyaan pemikiran: kalau IP C2 diganti besok, rule Anda masih berguna tidak? Jelaskan keterbatasannya dalam 3–5 kalimat

*Deliverable: `04_suricata.rules`, `04_test_output.txt` (hasil `suricata -r`), `04_tuning.md`*

### Task 5 - Laporan Eksekutif
Maksimal **1 halaman / 400 kata**, untuk manajemen non-teknis:
- Apa yang terjadi - tingkat kepastiannya berdasarkan bukti
- Apa yang **tidak** terbukti - hipotesis yang tertolak (ini wajib ada)
- Rekomendasi tindakan containment berikutnya

*Deliverable: `05_executive_summary.md`*

---

## Aturan Submission

1. Fork repo assignment → kerjakan di repo Anda → buat **Pull Request** ke repo utama dengan judul: `SOC-HO-001 - <Nama Anda>`
2. Struktur folder wajib:
```
.
├── setup_proof.txt
├── 01_triage.md
├── 02_flows.csv
├── 02_jitter_analysis.py
├── 02_analisis.md
├── 02_zeek_logs/
├── 03_tor_check.txt
├── 03_osint/
├── 03_validasi.md
├── 04_suricata.rules
├── 04_test_output.txt
├── 04_tuning.md
└── 05_executive_summary.md
```
3. Jangan commit file pcap (terlalu besar) - pcap asli tetap di Anda, cukup commit artefak analisis
4. **Plagiarisme antar-peserta akan dicek otomatis** - kemiripan tinggi = flag manual + viva tambahan

### Setelah submit
Anda akan dijadwalkan **viva 15 menit**. Format bebas: ditanya tentang perintah yang Anda jalankan, angka yang Anda hitung, dan kesimpulan Anda. **Tidak bisa menjelaskan hasil kerja sendiri = nilai analitis nol, terlepas seberapa bagus laporannya.**

---

## Deadline

**7 (tujuh) hari kalender** sejak tanggal rilis, pukul **23:59 WIB** hari ke-7.

| | |
|---|---|
| Estimasi effort | 8–14 jam kerja efektif |
| Terlambat submit | Diterima, tapi Anda masuk antrean viva terakhir dan PR ditandai `late` |

> Catatan: deadline ini sengaja ketat untuk mencegah menunda-nunda. 7 hari cukup untuk 8–14 jam kerja. Kalau Anda baru mulai hari ke-6, itu bukan masalah deadline.

---

## Definisi "Selesai"

Submission Anda dianggap selesai jika:
- [ ] Semua deliverable ada di struktur folder yang benar
- [ ] `setup_proof.txt` valid (hostname unik + timestamp dalam rentang assignment)
- [ ] `03_torlist_*.txt` adalah file asli hasil download (bukan ketik manual)
- [ ] `04_suricata.rules` lolos syntax check (`suricata -T`)
- [ ] Lolos viva 15 menit
- [ ] Anda bisa tidur tenang karena setiap kesimpulan di laporan punya bukti di folder `evidence` Anda

---

## Aturan Main

- **Individual.** Diskusi konsep boleh, berbagi pcap/jawaban/script tidak.
- **AI boleh, black box tidak.** Semua yang Anda submit harus bisa Anda jelaskan dan reproduksi di VM Anda dalam 5 menit di depan reviewer.

> *"The fittest survive" bukan berarti yang paling pintar - tapi yang paling mau berpikir berbasis bukti, dan tidak menyerah begitu saja.*

---

*Himura*
