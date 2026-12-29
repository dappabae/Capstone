# Laporan Perbaikan Chatbot HukumIn

## Perubahan yang dibuat

1. **Dataset tidak ikut image Docker runtime**
   - Sebelumnya, stage runtime hanya menyalin `dist`, `node_modules`, dan `package.json`.
   - `LegalQaService`/`DatasetService` membaca file dari folder `data/`, sehingga dataset tidak tersedia ketika container dijalankan.
   - Perbaikan: `Dockerfile` sekarang menyalin `/app/data` ke `./data`.

2. **Fallback dataset dapat menjawab dengan entri pertama yang tidak relevan**
   - Sebelumnya, ketika tidak ada hasil pencarian, `DatasetService.retrieve()` mengembalikan entri pertama dataset.
   - Perbaikan: hasil kosong tetap kosong; chatbot akan meminta klarifikasi daripada mengutip topik acak.

3. **Skor relevansi dan filter kategori diperbaiki**
   - Sebelumnya, skor gabungan untuk pengurutan juga diperlakukan sebagai skor kemiripan cosine.
   - Perbaikan: skor yang dilaporkan sekarang memakai cosine similarity asli; kandidat juga harus memiliki kecocokan kata inti yang memadai, dan kategori prediksi benar-benar dipakai sebagai filter. Jika pencarian kategori tidak menghasilkan kandidat, kode yang ada menjalankan fallback pencarian global.

4. **Konfigurasi mode AI dibuat eksplisit**
   - `.env.example` kini menyebut `CHAT_ANSWER_MODE=dataset` secara eksplisit.
   - README diperbarui agar tidak menyiratkan bahwa API key saja otomatis mengaktifkan model AI. Untuk mode AI, atur `CHAT_ANSWER_MODE=ai` dan kredensial/provider yang sesuai.

## Data yang diperiksa

- `data/Indonesian_Legal_QA_543_Baris.csv`: 543 baris data; kolom `Title`, `Link`, `Question`, `Answer`, `kategori`.
- `data/dataset_klasifikasi_kasus_hukum_500.csv`: 500 baris data; kolom `index`, `teks_laporan`, `kategori`.

## Pemeriksaan yang berhasil

- Pemeriksaan sintaks TypeScript dengan Node.js untuk `src/chat/legal-qa.service.ts` dan `src/chat/dataset.service.ts`.
- Pemeriksaan header dan jumlah baris kedua CSV.

## Pemeriksaan yang belum berhasil

`npm run build` belum dapat dijalankan karena dependensi tidak berhasil dipasang dalam batas waktu sesi (`nest: not found`). Karena itu, perubahan belum diklaim lolos build NestJS atau tes integrasi. Setelah mengunduh ZIP ini, jalankan:

```bash
npm ci
npm run build
npm run test:e2e
```

Jika menggunakan Docker, build ulang dan deploy image baru agar folder `data/` ikut tersedia.
