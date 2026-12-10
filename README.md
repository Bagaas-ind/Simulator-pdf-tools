<div align="center">

# Saroka — PDF Tools

**Kelola dokumen PDF dalam satu ruang kerja yang praktis, cepat, dan mudah digunakan.**

Manipulasi PDF langsung di browser, konversi gambar, kompresi dokumen, serta fitur AI opsional untuk membantu memahami dan membuat dokumen.

[![CI](https://github.com/Bagaas-ind/Simulator-pdf-tools/actions/workflows/ci.yml/badge.svg)](https://github.com/Bagaas-ind/Simulator-pdf-tools/actions/workflows/ci.yml)
[![Next.js](https://img.shields.io/badge/Next.js-14.2.15-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18-149ECA?logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![License](https://img.shields.io/badge/License-AGPL--3.0-blue)](./LICENSE)

**[Buka Aplikasi](https://simulator-pdf-tools.vercel.app)** · **[Laporkan Bug](https://github.com/Bagaas-ind/Simulator-pdf-tools/issues)** · **[Lihat Source Code](https://github.com/Bagaas-ind/Simulator-pdf-tools)**

</div>

---

## Daftar Isi

- [Tentang Proyek](#tentang-proyek)
- [Fitur](#fitur)
- [Teknologi](#teknologi)
- [Privasi dan Keamanan](#privasi-dan-keamanan)
- [Menjalankan Secara Lokal](#menjalankan-secara-lokal)
- [Pengujian dan CI](#pengujian-dan-ci)
- [Batasan yang Diketahui](#batasan-yang-diketahui)
- [Deployment](#deployment)
- [Kontribusi](#kontribusi)
- [Lisensi](#lisensi)

## Tentang Proyek

**Saroka** adalah aplikasi web untuk membantu pengguna mengelola dokumen PDF tanpa perlu memasang aplikasi desktop atau membuat akun.

Sebagian besar pemrosesan PDF dilakukan secara lokal di browser menggunakan `pdf-lib` dan Ghostscript WebAssembly. Fitur berbasis AI merupakan pengecualian: prompt atau teks yang dipilih pengguna dikirim ke endpoint server untuk diproses oleh layanan Groq.

> Repository: `Bagaas-ind/Simulator-pdf-tools`  
> Aplikasi: [simulator-pdf-tools.vercel.app](https://simulator-pdf-tools.vercel.app)

## Fitur

| Fitur | Deskripsi | Pemrosesan |
| --- | --- | --- |
| Pengelolaan halaman | Susun ulang, hapus, dan gandakan halaman PDF | Browser |
| Watermark & nomor halaman | Tambahkan watermark dan nomor halaman | Browser |
| Gabungkan PDF | Satukan beberapa dokumen PDF | Browser |
| Pisahkan PDF | Ekstrak halaman atau rentang halaman tertentu | Browser |
| Konversi gambar ke PDF | Ubah gambar JPG/PNG menjadi PDF | Browser |
| Konversi PDF ke PNG | Ekspor halaman PDF menjadi gambar PNG | Browser |
| Kompres PDF | Tulis ulang dokumen dan optimalkan gambar tertanam menggunakan Ghostscript WASM | Browser |
| Putar halaman | Putar halaman dengan sudut yang tersedia | Browser |
| Tanya PDF dengan AI | Ajukan pertanyaan dan ringkas teks hasil ekstraksi dengan rujukan halaman | Server AI |
| AI Generator | Buat draf surat, CV, laporan, dan dokumen lainnya | Server AI |

## Teknologi

| Teknologi | Peran |
| --- | --- |
| Next.js 14.2.15 (App Router) | Framework aplikasi |
| React 18 | Antarmuka pengguna |
| TypeScript 5 | Type safety |
| Tailwind CSS 3 | Styling |
| pdf-lib | Manipulasi dokumen PDF |
| Ghostscript WebAssembly | Kompresi PDF di browser |
| Vercel AI SDK + Groq | Fitur AI opsional |
| Node.js 20 + npm | Runtime dan package manager |

## Privasi dan Keamanan

Saroka dirancang agar pemrosesan dokumen utama tidak perlu mengunggah file ke server aplikasi.

- **Pemrosesan lokal:** fitur manipulasi PDF non-AI berjalan di browser. File PDF tidak dikirim ke server aplikasi untuk fitur-fitur tersebut.
- **Fitur Tanya PDF:** teks diekstrak di browser. Pertanyaan dan bagian teks yang dipilih dikirim ke endpoint AI untuk diproses.
- **AI Generator:** prompt dikirim ke endpoint server yang meneruskannya ke layanan Groq.
- **API key:** simpan `GROQ_API_KEY` sebagai environment variable server. Jangan gunakan prefix `NEXT_PUBLIC_`.
- **Validasi file:** pemeriksaan mencakup ekstensi, ukuran maksimum 100 MB, signature PDF, dan kemampuan parser untuk membuka file. Ini bukan jaminan deteksi seluruh file berbahaya.
- **Rate limiting:** limiter bawaan berjalan di memori per-instance. Pada deployment multi-instance/serverless, limiter ini bukan kuota global.
- **Dokumen sensitif:** hindari mengirim informasi rahasia atau data pribadi sensitif ke fitur AI.
- **Tanda tangan digital:** proses kompresi menulis ulang struktur PDF. Formulir, anotasi, bookmark, aksesibilitas, atau tanda tangan digital dapat berubah. Simpan dokumen asli.

## Menjalankan Secara Lokal

### Persyaratan

- Node.js 20
- npm
- Groq API key (opsional, hanya untuk fitur AI)

### 1. Clone repository

```bash
git clone https://github.com/Bagaas-ind/Simulator-pdf-tools.git
cd Simulator-pdf-tools
```

### 2. Instal dependensi

```bash
npm ci
```

### 3. Atur environment variable

Buat file `.env.local` di root proyek.

```env
GROQ_API_KEY=isi_api_key_kamu
# Opsional: model Groq yang digunakan
GROQ_MODEL=openai/gpt-oss-120b
```

Jika tidak mengatur `GROQ_API_KEY`, aplikasi tetap dapat dijalankan untuk fitur non-AI.

### 4. Jalankan development server

```bash
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000) di browser.

### Perintah yang tersedia

| Perintah | Kegunaan |
| --- | --- |
| `npm run dev` | Menjalankan development server |
| `npm test` | Menjalankan automated tests |
| `npm run build` | Membuat production build |
| `npm run start` | Menjalankan production server setelah build |

## Pengujian dan CI

GitHub Actions menjalankan workflow pada push ke branch `main` atau `feat/**`, serta pull request menuju `main`.

Pipeline saat ini menjalankan:

1. Checkout source code.
2. Setup Node.js 20 dan cache npm.
3. Instalasi dependensi menggunakan `npm ci`.
4. Automated tests menggunakan `npm test`.
5. Production build menggunakan `npm run build`.

Automated tests saat ini masih memiliki cakupan terbatas pada API guard. Alur manipulasi PDF dan antarmuka tetap membutuhkan pengujian integrasi serta pengujian manual tambahan.

## Batasan yang Diketahui

- Fitur AI membutuhkan `GROQ_API_KEY` yang valid dan layanan Groq yang tersedia.
- Ukuran file PDF maksimum saat ini adalah 100 MB. File besar tetap dapat menghabiskan memori browser.
- Ekspor PDF ke PNG dibatasi maksimal 30 halaman per proses.
- Hasil kompresi bergantung pada isi dokumen. PDF yang sebagian besar berisi teks mungkin tidak menjadi lebih kecil.
- Rate limiter bawaan tidak dibagikan antar-instance deployment.
- Kompatibilitas hasil kompresi dengan formulir, anotasi, bookmark, aksesibilitas, dan tanda tangan digital tidak dijamin.

## Deployment

Aplikasi dapat di-deploy ke Vercel:

1. Hubungkan repository ini ke proyek Vercel.
2. Atur environment variable sesuai kebutuhan.
3. Jalankan deployment.

Environment variable:

| Variable | Wajib | Keterangan |
| --- | --- | --- |
| `GROQ_API_KEY` | Tidak untuk fitur non-AI | API key layanan Groq |
| `GROQ_MODEL` | Tidak | Memilih model Groq; tersedia nilai default dari aplikasi |

Pastikan environment variable diatur pada environment deployment yang sesuai.

## Kontribusi

Kontribusi, laporan bug, dan saran pengembangan sangat terbuka.

1. Fork repository.
2. Buat branch baru untuk perubahan.
3. Jalankan `npm test` dan `npm run build`.
4. Buat pull request dengan deskripsi perubahan yang jelas.

Untuk laporan bug, sertakan langkah reproduksi, browser yang digunakan, dan pesan error jika tersedia. Jangan sertakan dokumen pribadi atau data sensitif.

## Lisensi

Proyek ini menggunakan **GNU Affero General Public License v3.0 (AGPL-3.0-only)**. Lihat file [LICENSE](./LICENSE) untuk ketentuan lengkap.

Ghostscript dan seluruh dependensi pihak ketiga tetap mengikuti lisensi serta pemberitahuan masing-masing.

---

<div align="center">

Dikembangkan oleh **[Bagaas-ind](https://github.com/Bagaas-ind)**

</div>
