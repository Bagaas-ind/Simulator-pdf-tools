<div align="center">

# Saroka — PDF Tools

**Satu ruang kerja untuk mengelola, mengonversi, dan memahami dokumen PDF.**

Repository utama aplikasi: **Simulator-pdf-tools**  
Aplikasi live: https://simulator-pdf-tools.vercel.app

[![Next.js](https://img.shields.io/badge/Next.js-14.2.15-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![License](https://img.shields.io/badge/License-AGPL--3.0-blue)](./LICENSE)

</div>

---

## Tentang

Saroka adalah aplikasi web PDF tanpa akun. Sebagian besar operasi dokumen dilakukan langsung di browser pengguna menggunakan `pdf-lib` dan Ghostscript WebAssembly. Fitur AI menggunakan endpoint server dan layanan Groq; fitur tersebut tidak termasuk pemrosesan lokal.

## Fitur

| Fitur | Kemampuan | Lokasi pemrosesan |
| --- | --- | --- |
| Atur halaman PDF | Susun ulang, hapus, gandakan, watermark, dan nomor halaman | Browser |
| Konversi PDF & gambar | JPG/PNG ke PDF dan halaman PDF ke PNG | Browser |
| Gabung & pisah | Gabungkan beberapa PDF atau ekstrak rentang halaman | Browser |
| Kompres PDF | Tulis ulang PDF dan optimalkan gambar tertanam dengan Ghostscript WASM | Browser |
| Putar halaman | Putar halaman PDF dengan sudut yang tersedia | Browser |
| Tanya PDF dengan AI | Ajukan pertanyaan dan ringkas teks hasil ekstraksi dengan rujukan halaman | Teks terpilih dikirim ke server AI |
| AI Generator | Buat draf surat, CV, laporan, dan dokumen lain | Prompt dikirim ke server AI |

## Teknologi

- Next.js 14.2.15 (App Router), React 18, TypeScript 5
- Tailwind CSS 3
- `pdf-lib` untuk manipulasi dokumen
- Ghostscript WebAssembly untuk kompresi PDF
- Vercel AI SDK dan Groq untuk fitur AI
- Node.js 20 direkomendasikan untuk pengembangan dan CI

## Menjalankan secara lokal

### Persyaratan

- Node.js 20
- npm
- Groq API key (hanya jika ingin menggunakan fitur AI)

### Instalasi

```bash
git clone https://github.com/Bagaas-ind/Simulator-pdf-tools.git
cd Simulator-pdf-tools
npm ci
```

Buat file `.env.local`:

```env
GROQ_API_KEY=isi_api_key_kamu
# Opsional
GROQ_MODEL=openai/gpt-oss-120b
```

Jalankan development server:

```bash
npm run dev
```

Buka http://localhost:3000.

### Pemeriksaan

```bash
npm test
npm run build
```

GitHub Actions menjalankan instalasi bersih, automated test, dan production build pada push serta pull request ke branch utama.

## Privasi dan keamanan

- Fitur manipulasi PDF non-AI memproses file di browser dan tidak mengunggah file PDF ke server aplikasi.
- Fitur Tanya PDF mengekstrak teks di browser, lalu mengirim pertanyaan dan bagian teks yang dipilih ke endpoint AI. Jangan gunakan fitur ini untuk dokumen rahasia atau data pribadi sensitif.
- AI Generator mengirim prompt ke endpoint server yang meneruskannya ke Groq. Simpan `GROQ_API_KEY` hanya sebagai environment variable server; jangan gunakan prefix `NEXT_PUBLIC_`.
- Endpoint AI memiliki validasi input, batas ukuran request, dan rate limiter memori per-instance. Rate limiter ini bukan kuota global untuk deployment multi-instance/serverless. Untuk penggunaan publik berskala besar, gunakan rate limiter terdistribusi dan pantau biaya API.
- Validasi file mencakup ekstensi, ukuran maksimum 100 MB, signature PDF, dan kemampuan parser untuk membukanya. Validasi tersebut membantu menolak file yang tidak sesuai, tetapi bukan jaminan bahwa semua file berbahaya dapat dideteksi.
- Kompresi menulis ulang struktur PDF. Formulir, anotasi, bookmark, aksesibilitas, atau tanda tangan digital dapat berubah. Simpan dokumen asli dan jangan mengandalkan hasil kompresi untuk mempertahankan tanda tangan digital.
- Gunakan browser dan dependensi yang selalu diperbarui. Jangan mengunggah dokumen yang tidak berhak kamu proses.

## Batasan yang diketahui

- Fitur AI membutuhkan `GROQ_API_KEY` yang valid dan ketersediaan layanan Groq.
- Batas ukuran file PDF yang diterima saat ini adalah 100 MB. File besar tetap dapat menghabiskan memori browser.
- Ekspor PDF ke PNG dibatasi maksimal 30 halaman per proses.
- Hasil kompresi bergantung pada isi PDF; dokumen yang sebagian besar berisi teks mungkin tidak menjadi lebih kecil.
- Rate limiter bawaan berjalan di memori instance, bukan penyimpanan bersama.
- Automated tests saat ini mencakup utilitas API guard; alur manipulasi PDF dan UI tetap memerlukan pengujian integrasi/manual tambahan.

## Deployment

Aplikasi dapat di-deploy ke Vercel dengan menghubungkan repository ini dan mengatur environment variable:

- `GROQ_API_KEY` — diperlukan untuk fitur AI.
- `GROQ_MODEL` — opsional untuk memilih model Groq.

Pastikan konfigurasi environment variable tersedia untuk environment deployment yang digunakan.

## Lisensi

Proyek ini menggunakan **GNU Affero General Public License v3.0 (AGPL-3.0)**. Lihat [LICENSE](./LICENSE). Ghostscript dan dependensi pihak ketiga tetap mengikuti lisensi serta pemberitahuan masing-masing.

---

Dikelola oleh [Bagaas-ind](https://github.com/Bagaas-ind).
