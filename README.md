# i♥gym — Agentic AI Fitness Coach & Smart Budget

> **Tech League GDGoC IPB 2026/27 — Software Development**  
> Tema: *"Agentic Era: Human-AI Collaboration in the Digital Economy"*

Banyak orang yang super semangat daftar gym di awal bulan karena ikut-ikutan teman alias FOMO, tapi berhenti di tengah jalan dan merugi secara finansial. **iLovegym** hadir sebagai asisten pintar yang menggabungkan jadwal latihan terukur dengan pengelolaan anggaran fitness agar kamu tetap konsisten tanpa menguras kantong.

---

## 1. Tim Pengembang — ANAK GEN Z
| Nama | Peran | Fokus Pengerjaan |
| :--- | :--- | :--- |
| **Mahsan** | Backend & AI Agent | Arsitektur serverless Vercel, Upstash Redis, keamanan API, serta sistem Tool Calling & Approval Gate |
| **Yasser Sungkar** | Frontend & UI/UX | Desain antarmuka responsif (HP & laptop), 3 tema gym, interaksi visual, dan pengalaman pengguna |
| **M Sahel Fadillah** | Research, QA & Pitch | Riset *Digital Economy*, skenario pengujian end-to-end, validasi fitur, & materi presentasi |

---

## 2. Key Features
- **🐼 Coach Mochi AI & Agentic Workspace (`api/agent.js`):**
  - **Reasoning & Live Execution Trace:** Memecah instruksi kompleks (misal lutut nyeri + jadwal padat + batas budget) menjadi 4 tahap transparan (*Baca Konteks → Tool Calling → Susun Rencana → Approval Gate*).
  - **Real Tool Calling + Vision:** Membaca data nyata jadwal, rekor PR, dan anggaran di Upstash Redis, plus mendukung pemindaian foto struk/makanan.
  - **Human-in-the-Loop Approval Gate:** AI tidak pernah mengubah data secara diam-diam. Semua usulan tampil dalam perbandingan **Before → After** untuk kamu **Setujui** atau **Tolak**.
  - **Riwayat Chat Permanen & Safety Guardrails:** Obrolan bersama Coach Mochi tersimpan otomatis (bisa buat obrolan baru, ubah nama, dan hapus *inline*) serta dilengkapi batas keamanan agar tetap di topik gym & budget.
- **💰 Budget & Digital Economy (`Budget`):**
  - **Fitness Wallet & Cost-per-Session:** Menghitung otomatis biaya per sesi dari iuran membership, lengkap dengan slider simulasi *"Harga Sebuah Kemalasan"*.
  - **Smart Wishlist, Katalog UMKM Lokal & Split-Cost:** Menahan belanja impulsif lewat prioritas (*Krusial*, *Penunjang*, *Opsional*), alternatif produk UMKM lokal hemat, dan kalkulator patungan PT/alat.
  - **Gym & Budget Wrapped (PNG):** Unduh poster ringkasan progres & penghematan 1-klik langsung dari browser.
- **🏋️ Tracker Latihan, Progres & Komunitas:**
  - **Ritme Minggu Ini:** Atur pola split Senin–Minggu langsung di Beranda dengan 4 preset 1-klik.
  - **Progres & Kalkulator Lengkap:** **Kalkulator Piringan Barbel Visual**, Kalkulator **1RM & BMI**, grafik berat badan, serta sistem Level & Lencana.
  - **Timer Istirahat (Mode Fokus & Layar Penuh `⛶`):** Hitung mundur bersih dengan notifikasi ramah + opsi tambah `+30 dtk`.
  - **Kenangan, Playlist & Side Chat Streak:** Galeri foto 5 kategori dengan ide caption kocak, Playlist Gym, Side Chat dengan Streak harian WIB, **Statistik Pengunjung Real-Time** di footer, serta 3 pilihan tema gym (*Volt Gym*, *Iron Crimson*, *Prestige Gold*).

---

## 3. Tech Stack
- **Frontend:** HTML5, CSS3 (Responsive Mobile-First & Multi-Theme Variables), Vanilla JavaScript
- **Backend / Serverless:** Vercel Node.js Serverless Functions (`api/agent.js`, `api/sync.js`, `api/chat-media.js`)
- **AI Engine:** Google Gemini API (`gemini-2.5-flash` dengan header `x-goog-api-key`, model fallback otomatis, & hybrid planner)
- **Database:** Upstash Redis (REST Pipeline untuk sinkronisasi cloud, profil sosial, streak chat, & pengunjung harian WIB)

---

## 4. System Prerequisites
- Node.js **v18+** (untuk menjalankan server lokal via `npx vercel dev`)
- Akun **Vercel** & database **Upstash Redis** (Free Tier)
- **Google AI Studio API Key** (`GEMINI_API_KEY`)

---

## 5. Environment Variables
Salin `.env.example` menjadi `.env.local` untuk tes lokal, atau pasang langsung di **Vercel → Settings → Environment Variables**:

```env
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-2.5-flash
UPSTASH_REDIS_REST_URL=your_upstash_redis_rest_url_here
UPSTASH_REDIS_REST_TOKEN=your_upstash_redis_rest_token_here
```
*(Variabel bawaan integrasi Vercel Storage `KV_REST_API_URL` dan `KV_REST_API_TOKEN` juga otomatis terbaca.)*

---

## 6. Getting Started
```bash
# Clone repository
git clone https://github.com/<username-tim>/ilovegym-vercel.git
cd ilovegym-vercel

# Hubungkan ke project Vercel & tarik env (opsional)
npx vercel link
npx vercel env pull .env.local

# Jalankan lokal
npx vercel dev
```
Lalu buka `http://localhost:3000`.

---

## 7. Usage Example
1. Buka tab **AI Agent** lalu klik **✨ Isi Data Demo Juri** jika ingin langsung mencoba dengan data sampel.
2. Pilih preset atau ketik perintah, misalnya:
   > *"Lutut agak nyeri dan jadwal minggu ini padat. Tolong atur ulang latihan biar streak aman, dan prioritaskan wishlist dengan budget Rp250.000."*
3. Klik **🚀 Jalankan Agent** dan amati **Live Execution Trace** serta **Tools Dipanggil ke Database**.
4. Tinjau perbandingan **Before → After** di **Human-in-the-Loop Approval Gate**, lalu klik **✅ Setujui & Terapkan** (atau **❌ Tolak**).

---

## 8. Demo Credentials & Access
- **Live URL (Zero-Login):** [https://ilovegym.vercel.app](https://ilovegym.vercel.app) — Seluruh fitur langsung bisa dipakai tanpa login.
- **Mode Demo 1-Klik di Header (`✨ Demo`):** Klik tombol **`✨ Demo`** di pojok kanan atas header untuk langsung mengisi seluruh data sampel (jadwal, histori berat badan, BMI, Cost-per-Session, wishlist, & profil) sekaligus. Data asli pengguna otomatis di-backup, dan cukup klik **`✕ Keluar Demo`** untuk mengembalikan/membersihkan data dalam 1 klik.
- **Akun Cloud Sync Demo (Opsional untuk uji Profil Publik & Side Chat):** Gunakan kode **`demo-juri-tl26-2027`** di **Profil → Akun → Hubungkan**.

---

## 9. License, Acknowledgments & Declarations
- **Lisensi:** MIT License.
- **Deklarasi Pengembangan & Penggunaan AI (Tech League 2026):**
  - *Basis Proyek Awal:* Struktur dasar pencatat latihan (*Beranda, Jadwal, Rutinitas, Playlist, Galeri, Profil & Side Chat*).
  - *Pengembangan Baru untuk Kompetisi (7 Des 2026 – 6 Jan 2027):* Implementasi penuh **Coach Mochi & AI Agent (`api/agent.js`)** dengan Gemini Function Calling, riwayat chat permanen, *Live Execution Trace*, *Safety Guardrails*, & **Human-in-the-Loop Approval Gate**; modul **Digital Economy** (*Fitness Wallet, Cost-per-Session, Simulasi Kemalasan, Katalog UMKM Lokal, Split-Cost, Gym Wrapped PNG*); **Ritme Minggu Ini** editable; **Kalkulator Piringan Barbel Visual, 1RM & BMI**; **Timer Fullscreen**; **Statistik Pengunjung Real-Time**; serta perombakan UI/UX responsif.
  - Alat bantu AI dimanfaatkan secara wajar untuk brainstorming, penulisan boilerplate, dan debugging selama pengembangan, sementara seluruh arsitektur, alur logika, dan pengujian diverifikasi langsung oleh Tim **ANAK GEN Z**.
