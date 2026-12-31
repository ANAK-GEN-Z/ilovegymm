# iLovegym — Agentic AI Fitness Coach & Smart Budget

> **Tech League GDGoC IPB 2026/27 — Software Development**
> Tema: *"Agentic Era: Human-AI Collaboration in the Digital Economy"*

**iLovegym** adalah aplikasi web pendamping latihan gym dan pengelolaan anggaran kebugaran yang dikembangkan oleh **Tim ANAK GEN Z**. Berangkat dari masalah nyata mahasiswa/Gen Z yang sering FOMO di awal bulan (membership + suplemen) lalu malas di tengah jalan, iLovegym menggabungkan pencatatan latihan dengan **AI Coach & Smart Budget Agent** agar kebiasaan olahraga tetap jalan dan dompet tidak bocor.

---

## 1. Tim Pengembang (ANAK GEN Z)
| Nama | Peran | Fokus Kontribusi |
| :--- | :--- | :--- |
| **Mahsan** | Backend & AI Agent | Arsitektur serverless Vercel, integrasi Upstash Redis, & alur Tool Calling + Approval Gate |
| **Yasser Sungkar** | Frontend & UI/UX | Desain antarmuka responsif (desktop & HP), tema gym, interaksi komponen, & pengalaman pengguna |
| **M Sahel Fadillah** | Research, QA & Pitch | Riset sudut *Digital Economy*, skenario uji coba end-to-end, validasi fitur, & materi demo |

---

## 2. Key Features
- **AI Coach & Smart Budget Agent (`api/agent.js`):**
  - **Reasoning & Task Decomposition:** Memecah instruksi pengguna (misalnya kondisi lutut nyeri, jadwal padat, dan batas anggaran) menjadi langkah analisis terstruktur dengan indikator *Live Execution Trace*.
  - **Tool Calling ke Data Nyata:** Memanggil fungsi internal (`get_workout_summary`, `get_personal_records`, `get_economy_and_wishlist`, `propose_plan_and_budget_changes`) untuk membaca data latihan dan anggaran di Upstash Redis, termasuk dukungan scan foto struk/makanan.
  - **Human-in-the-Loop Approval Gate:** Agen tidak mengubah database secara sepihak. Semua usulan perubahan jadwal dan prioritas belanja ditampilkan dalam perbandingan **Before → After** untuk disetujui atau ditolak pengguna.
- **Digital Economy & Smart Spending (`Budget`):**
  - **Fitness Wallet & Cost-per-Session:** Menghitung biaya per sesi berdasarkan iuran gym dan kehadiran bulan berjalan, lengkap dengan simulasi interaktif *Harga Sebuah Kemalasan*.
  - **Smart Wishlist & Katalog UMKM Lokal:** Memilah barang (*Krusial*, *Penunjang*, *Opsional*) untuk menekan pembelian impulsif, ditambah alternatif produk UMKM lokal dan kalkulator patungan (*split-cost*).
  - **Gym & Budget Wrapped (PNG):** Ekspor kartu ringkasan progres & penghematan ke gambar PNG siap bagikan.
- **Tracker Latihan, Progres & Social Streak:**
  - **Ritme Minggu Ini** yang bisa diatur langsung dengan preset split gym, kalender tahunan, timer istirahat mode fokus, kalkulator 1RM & BMI, galeri foto terkompresi, dan Side Chat real-time dengan streak harian WIB.

---

## 3. Tech Stack
- **Frontend:** HTML5, CSS3 (Responsive Layout & Multi-Theme Variables), Vanilla JavaScript
- **Backend / Serverless:** Vercel Node.js Serverless Functions (`api/agent.js`, `api/sync.js`, `api/chat-media.js`)
- **AI Engine:** Google Gemini API (`gemini-2.5-flash` Function Calling + Fallback Planner)
- **Database:** Upstash Redis (REST API Pipeline)

---

## 4. System Prerequisites
- Node.js **v18+** (jika ingin menjalankan `vercel dev` di lokal)
- Akun **Vercel** & database **Upstash Redis** (Free Tier)
- **Google AI Studio API Key** (`GEMINI_API_KEY`)

---

## 5. Environment Variables
Salin `.env.example` menjadi `.env.local` (untuk lokal) atau atur langsung di **Vercel → Settings → Environment Variables**:

```env
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-2.5-flash
UPSTASH_REDIS_REST_URL=https://xxxx.upstash.io
UPSTASH_REDIS_REST_TOKEN=xxxx
```
*(Catatan: `KV_REST_API_URL` dan `KV_REST_API_TOKEN` dari integrasi Vercel Storage juga didukung otomatis.)*

---

## 6. Getting Started
```bash
# Clone repository
git clone https://github.com/<username-tim>/ilovegym-vercel.git
cd ilovegym-vercel

# Jalankan secara lokal menggunakan Vercel CLI
npx vercel dev
```
Lalu buka `http://localhost:3000`.

---

## 7. Usage Example
1. Buka tab **AI Agent** lalu klik **Isi Data Demo Juri** jika ingin langsung mencoba dengan data sampel.
2. Pilih salah satu skenario cepat atau tulis perintah sendiri, misalnya:
   > *"Lutut agak nyeri dan jadwal minggu ini padat. Tolong atur ulang latihan biar streak aman, dan prioritaskan wishlist dengan budget Rp250.000."*
3. Klik **Jalankan Agent** dan amati proses **Baca Konteks → Tool Calling → Susun Rencana → Approval Gate**.
4. Tinjau perbandingan **Before → After**, lalu klik **Setujui & Terapkan** (atau **Tolak**) untuk menguji kendali manusia.

---

## 8. Demo Credentials & Access
- **Akses Langsung Tanpa Login:** Seluruh fitur dapat langsung dicoba di URL deployment tanpa perlu membuat akun. Tersedia tombol **Isi Data Demo Juri** di halaman AI Agent dan Budget.
- **Sinkronisasi Cloud (Opsional):** Buka **Profil → Akun**, klik **Buat kode baru** lalu **Hubungkan** untuk menyimpan dan menyinkronkan data ke Upstash Redis.

---

## 9. License, Acknowledgments & Declarations
- **Lisensi:** MIT License.
- **Deklarasi Pengembangan & Penggunaan AI (Tech League 2026):**
  - *Basis Proyek Awal:* Struktur dasar catatan latihan gym (*Beranda, Jadwal, Rutinitas, Playlist, Galeri, Profil & Side Chat*).
  - *Pengembangan Baru untuk Kompetisi (7 Des 2026 – 6 Jan 2027):* Modul **AI Coach & Smart Budget Agent (`api/agent.js`)** dengan Gemini Tool Calling & Human-in-the-Loop Approval Gate, modul **Digital Economy** (*Fitness Wallet, Cost-per-Session, Simulasi Efisiensi, Katalog UMKM Lokal, Split-Cost, Gym Wrapped PNG*), **Ritme Minggu Ini** interaktif, **Kalkulator 1RM & BMI**, **Mode Demo Juri**, serta perombakan UI/UX responsif.
  - Alat bantu AI digunakan secara wajar untuk membantu brainstorming, penulisan boilerplate, dan debugging selama proses pengembangan, dengan seluruh arsitektur, alur logika, dan pengujian diverifikasi oleh tim.
