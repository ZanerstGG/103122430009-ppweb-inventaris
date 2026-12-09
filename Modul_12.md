# LAPORAN PRAKTIKUM

*Disusun untuk memenuhi Tugas Laporan Praktikum Mata Kuliah Perancangan dan Pemrograman Web*

<br><br>

<img src="screenshot/TUP_Vertikal copy.png" alt="Deskripsi Gambar" width="300" height="300" />

<br><br>

**Disusun oleh :**

| Nama | NIM |
|---|---|
| Izzan Maula Rifqi | 103122430009 |

<br><br>

### PROGRAM STUDI S1 SOFTWARE ENGINEERING
### TELKOM UNIVERSITY PURWOKERTO
### 2026 / 2027

</div>

<br>

---

# Laporan Praktikum 12:Testing + Optimisasi Performa


Laporan ini berisi bukti pengujian (screenshot) dari langkah-langkah pada dokumen **"Modul 12 — Testing + Optimisasi Performa pada Project Inventaris Toko"** yang diberikan asisten praktikum. Semua perintah dijalankan di folder `inventaris-be`, dan semua screenshot disimpan di folder [`screenshot/`](screenshot/).

## Daftar Isi

- [Bab 1. Persiapan dan Baseline](#bab-1-persiapan-dan-baseline)
- [Bab 2. Unit Test Service dengan Mock](#bab-2-unit-test-service-dengan-mock)
- [Bab 3. Unit Test AuthService dan Controller](#bab-3-unit-test-authservice-dan-controller)
- [Bab 4. E2E Test dengan Supertest](#bab-4-e2e-test-dengan-supertest)
- [Bab 5. Coverage](#bab-5-coverage)
- [Bab 6. Optimisasi Query: Filter di Database dan Pagination](#bab-6-optimisasi-query-filter-di-database-dan-pagination)
- [Bab 7. Index Basis Data lewat Migrasi](#bab-7-index-basis-data-lewat-migrasi)
- [Bab 8. Bukti Dampak: EXPLAIN ANALYZE, Query Logging, dan N+1](#bab-8-bukti-dampak-explain-analyze-query-logging-dan-n1)
- [Bab 9. Ringkasan](#bab-9-ringkasan)
- [Bab 10. Cek Akhir](#bab-10-cek-akhir)
- [Rekap Hasil](#rekap-hasil)

---

## Bab 1. Persiapan dan Baseline

### 1.1 `npm test` pada kondisi awal

**Perintah:** `npm test`

**Harapan:** test bawaan masih merah karena `PrismaService` belum di-mock.

**Hasil:** **4 failed (4)**. Error-nya NestJS tidak bisa menemukan `PrismaService` di dalam `RootTestModule`. Ini titik awal (baseline) sebelum unit test diperbaiki dengan mock.

![Bab 1 - npm test kondisi awal, 4 failed](screenshot/01.png)

---

## Bab 2. Unit Test Service dengan Mock

### 2.1 Unit test service (CategoriesService dan ProductsService)

**Perintah:** `npm test -- service`

**Harapan:** semua test service hijau.

**Hasil:** **2 test file, 24 test passed (24)**. `categories.service.spec.ts` ada 11 test, `products.service.spec.ts` ada 13 test. PrismaService diganti mock, jadi test tidak butuh database.

![Bab 2 - npm test -- service, 24 passed](screenshot/02.png)

---

## Bab 3. Unit Test AuthService dan Controller

### 3.1 Semua unit test

**Perintah:** `npm test`

**Harapan:** `Test Files 5 passed (5)`, `Tests 37 passed (37)`.

**Hasil:** **5 file, 37 test passed**. Sudah termasuk `auth.service.spec.ts` dan test controller yang mengecek `@UseGuards(JwtAuthGuard)` di tingkat kelas.

![Bab 3 - npm test, 37 passed](screenshot/03.png)

### 3.2 Cek TypeScript dan lint

**Perintah:** `npx tsc --noEmit` lalu `npm run lint`

**Harapan:** `tsc` tanpa output, lint hanya menyisakan 1 error lama di `src/main.ts`.

**Hasil:** `tsc` tidak mengeluarkan error. Lint menemukan **1 error** `no-floating-promises` di `src/main.ts:23` (`bootstrap();`). Ini error lama dari project, sesuai catatan di dokumen.

![Bab 3 - tsc --noEmit dan npm run lint](screenshot/04.png)

---

## Bab 4. E2E Test dengan Supertest

### 4.1 E2E test

**Perintah:** `npm run test:e2e`

**Harapan:** `Test Files 2 passed (2)`, `Tests 26 passed (26)`.

**Hasil:** **2 file, 26 test passed**. Baris merah `ERROR [HttpExceptionFilter] ... -> 400/401/404/409` adalah log dari test yang sengaja menguji kasus gagal, jadi memang wajar muncul.

![Bab 4 - npm run test:e2e, 26 passed](screenshot/05.png)

---

## Bab 5. Coverage

### 5.1 Laporan coverage

**Perintah:** `npm run test:cov`

**Harapan:** tabel cakupan muncul. Service tercakup penuh, sedangkan `main.ts`, filter, dan strategy 0% karena hanya diuji lewat E2E.

**Hasil:** 37 test passed dan tabel coverage tampil. `auth.service.ts` **100%**, `main.ts` dan `app.module.ts` **0%**.

![Bab 5 - npm run test:cov](screenshot/06.png)

---

## Bab 6. Optimisasi Query: Filter di Database dan Pagination

### 6.1 Unit test setelah perubahan `findAll`

**Perintah:** `npm test`

**Harapan:** `Tests 37 passed (37)`.

**Hasil:** **37 passed**. Test `tanpa filter: pagination default (skip 0, take 20), terbaru dulu, menyertakan kategori` hijau.

![Bab 6 - npm test, 37 passed](screenshot/07.png)

### 6.2 E2E test dengan blok pagination

**Perintah:** `npm run test:e2e`

**Harapan:** `Test Files 2 passed (2)`, `Tests 32 passed (32)`.

**Hasil:** **32 passed**. Validasi baru ikut teruji: `take=101 -> 400`, `skip=-1 -> 400`, `take=abc -> 400`.

![Bab 6 - npm run test:e2e, 32 passed](screenshot/08.png)

### 6.3 Uji manual REST Client: pagination `skip=0&take=10`

**Request:** `GET http://localhost:3001/products?skip=0&take=10` (dengan token login)

**Harapan:** 200 dengan maksimal 10 baris.

**Hasil:** **`HTTP/1.1 200 OK`**, dan data produk yang dikembalikan tidak lebih dari 10.

![Bab 6 - GET /products?skip=0&take=10, 200 OK](screenshot/09.png)

### 6.4 Uji manual REST Client: filter stok menipis

**Request:** `GET http://localhost:3001/products?lowStock=true`

**Harapan:** 200, hanya berisi produk dengan `stock <= minStock`.

**Hasil:** **200 OK**. Yang tampil hanya produk dengan stok menipis, contohnya *Kopi Sachet* (`stock: 2`, `minStock: 5`). Produk dengan stok aman tidak ikut muncul. Ini membuktikan filter `lowStock` sekarang berjalan di database (Prisma field reference `fields.minStock`), bukan lagi di JavaScript.

![Bab 6 - GET /products?lowStock=true, 200 OK](screenshot/10.png)

### 6.5 Uji manual REST Client: `take` melebihi batas

**Request:** `GET http://localhost:3001/products?take=101`

**Harapan:** 400.

**Hasil:** **`HTTP/1.1 400 Bad Request`**, karena `take` dibatasi `@Max(100)` di `query-product.dto.ts`.

![Bab 6 - GET /products?take=101, 400 Bad Request](screenshot/11.png)

### 6.6 Demo test bisa merah: `DEFAULT_TAKE = 21`

**Langkah:** ubah `const DEFAULT_TAKE = 20;` menjadi `21` di `products.service.ts`, lalu jalankan `npm test -- products.service`.

**Harapan:** test default pagination merah.

**Hasil:** **2 failed | 11 passed**. Test default pagination merah karena mengharapkan `take: 20` tapi menerima `21`. Test lowStock ikut merah karena juga memakai `take` default 20. Artinya unit test benar-benar menjaga nilai default pagination.

![Bab 6 - DEFAULT_TAKE 21, test merah](screenshot/12.png)

### 6.7 Kembalikan `DEFAULT_TAKE = 20`

**Langkah:** kembalikan nilainya ke `20`, lalu jalankan lagi `npm test -- products.service`.

**Hasil:** **13 passed (13)**, semua hijau kembali.

![Bab 6 - DEFAULT_TAKE 20, test hijau](screenshot/13.png)

---

## Bab 7. Index Basis Data lewat Migrasi

Di `prisma/schema.prisma` (model `Product`) ditambahkan:

```prisma
@@index([categoryId])
@@index([createdAt])
```

### 7.1 Migrasi `add_product_indexes`

**Perintah:** `npx prisma migrate dev --name add_product_indexes`

**Harapan:** folder migrasi baru berisi dua `CREATE INDEX`, tanpa reset database.

**Hasil:** migrasi `20261209061243_add_product_indexes` berhasil dibuat dan diterapkan (*Your database is now in sync with your schema*). Isi `migration.sql`:

```sql
CREATE INDEX "products_categoryId_idx" ON "products"("categoryId");
CREATE INDEX "products_createdAt_idx" ON "products"("createdAt");
```

![Bab 7 - prisma migrate dev add_product_indexes](screenshot/14.png)

### 7.2 Cek index di pgAdmin

**Query:** `SELECT indexname FROM pg_indexes WHERE tablename = 'products';`

**Harapan:** 4 index.

**Hasil:** muncul **4 index**: `products_pkey`, `products_sku_key`, `products_categoryId_idx`, `products_createdAt_idx`.

![Bab 7 - daftar index tabel products di pgAdmin](screenshot/15.png)

### 7.3 Unit test setelah migrasi

**Perintah:** `npm test`

**Hasil:** **5 file, 37 passed (37)**. Penambahan index tidak merusak apa pun.

![Bab 7 - npm test, 37 passed](screenshot/16.png)

### 7.4 E2E test setelah migrasi

**Perintah:** `npm run test:e2e`

**Hasil:** **2 file, 32 passed (32)**.

![Bab 7 - npm run test:e2e, 32 passed](screenshot/17.png)

---

## Bab 8. Bukti Dampak: EXPLAIN ANALYZE, Query Logging, dan N+1

### A. EXPLAIN ANALYZE (sebelum dan sesudah index)

Pengukuran dilakukan di pgAdmin (database `inventaris`, PostgreSQL 19) memakai **200.000 baris contoh** di schema terpisah `bench`, jadi tabel `products` asli tidak tersentuh. Setelah selesai, schema dibersihkan dengan `DROP SCHEMA bench CASCADE;`.

Query yang diukur:

| Kode | Query |
|---|---|
| Q1 | filter kategori + urut terbaru: `WHERE "categoryId" = 'cat-3' ORDER BY "createdAt" DESC LIMIT 20` |
| Q2 | tanpa filter: `ORDER BY "createdAt" DESC LIMIT 20` |
| Q3 | stok menipis: `WHERE stock <= "minStock" ORDER BY "createdAt" DESC LIMIT 20` |
| Q4 | hitung per kategori: `SELECT count(*) ... WHERE "categoryId" = 'cat-3'` |

#### Sebelum index

**Q1:** `Parallel Seq Scan` + `Sort (top-N heapsort)`, `Rows Removed by Filter: 63333`.

![Bab 8 - Q1 sebelum index](screenshot/18.png)

**Q2:** `Parallel Seq Scan` + `Sort`, **Execution Time 119,788 ms**.

![Bab 8 - Q2 sebelum index](screenshot/19.png)

**Q3:** `Parallel Seq Scan`, `Rows Removed by Filter: 62986`, **Execution Time 206,667 ms**.

![Bab 8 - Q3 sebelum index](screenshot/20.png)

**Q4:** `Parallel Seq Scan`, `Rows Removed by Filter: 63333`.

![Bab 8 - Q4 sebelum index](screenshot/21.png)

#### Sesudah index

Index yang dipasang sama dengan migrasi: `products_categoryId_idx` dan `products_createdAt_idx`, lalu `ANALYZE bench.products;`.

**Q1:** `Index Scan Backward using products_createdAt_idx`. Baris yang dibuang turun dari 63.333 menjadi 363.

![Bab 8 - Q1 sesudah index](screenshot/22.png)

**Q2:** `Index Scan Backward using products_createdAt_idx`, **Execution Time 0,099 ms**.

![Bab 8 - Q2 sesudah index](screenshot/23.png)

**Q3:** `Index Scan Backward` + `Filter (stock <= "minStock")`, **Execution Time 0,702 ms**.

![Bab 8 - Q3 sesudah index](screenshot/24.png)

**Q4:** `Index Only Scan using products_categoryId_idx`, **Execution Time 18,829 ms**.

![Bab 8 - Q4 sesudah index](screenshot/25.png)

#### Perbandingan

| Query | Sebelum index | Sesudah index |
|---|---|---|
| Q1 filter kategori + urut terbaru | Parallel Seq Scan + Sort, buang 63.333 baris | Index Scan Backward (createdAt), buang 363 baris |
| Q2 tanpa filter, urut terbaru | Parallel Seq Scan + Sort, 119,788 ms | Index Scan Backward, 0,099 ms |
| Q3 stok menipis | Parallel Seq Scan + Sort, 206,667 ms | Index Scan Backward + Filter, 0,702 ms |
| Q4 hitung per kategori | Parallel Seq Scan, buang 63.333 baris | Index Only Scan (categoryId), 18,829 ms |

**Catatan:** dokumen modul (diuji di PostgreSQL 16) mencatat Q4 sebagai `Bitmap Index Scan`. Di PostgreSQL 19 planner memilih `Index Only Scan`. Intinya tetap sama: query sudah memakai index `products_categoryId_idx` dan tidak lagi memindai seluruh tabel.

### B. Query logging Prisma (opsional)

Di `src/prisma/prisma.service.ts` ditambahkan constructor:

```ts
constructor() {
  // PRISMA_LOG_QUERY=true -> cetak SQL tiap query ke terminal (untuk belajar/debug)
  super({ log: process.env.PRISMA_LOG_QUERY === 'true' ? ['query'] : [] });
}
```

Server dijalankan dengan `$env:PRISMA_LOG_QUERY = "true"` lalu `npm run start:dev`, kemudian dipanggil `GET /products?lowStock=true&take=5` dari REST Client.

**Hasil:** terminal menampilkan SQL hasil Prisma dengan bagian yang dicari: `WHERE "public"."products"."stock" <= "public"."products"."minStock"`, `ORDER BY "public"."products"."createdAt" DESC`, serta `LIMIT $1 OFFSET $2`.

![Bab 8 - query log GET /products?lowStock=true&take=5](screenshot/26.png)

### C. Cek N+1 query

Dengan query log masih aktif, dipanggil `GET /categories`.

**Hasil:** untuk daftar kategori beserta jumlah produknya hanya ada **1 query**, yaitu `SELECT ... FROM "public"."categories" LEFT JOIN (SELECT ... COUNT(*) ... GROUP BY "categoryId") ...`. Jumlah produk dihitung sekaligus lewat `include: { _count: ... }`, bukan satu query per kategori, jadi **tidak terjadi N+1**. Query ke tabel `users` di atasnya berasal dari pengecekan token JWT.

![Bab 8 - query log GET /categories, tanpa N+1](screenshot/27.png)

---

## Bab 9. Ringkasan

Bab 9 di dokumen berisi ringkasan untuk asisten praktikum: daftar file yang berubah, perbedaan dengan modul, urutan demo kelas, dan tabel sintaks penting. Tidak ada langkah pengujian baru di bab ini, jadi tidak ada screenshot.

---

## Bab 10. Cek Akhir

Semua pengujian dijalankan ulang secara berurutan sebagai pemeriksaan penutup. `prisma migrate dev` dan skrip EXPLAIN ANALYZE tidak diulang karena sudah dijalankan di Bab 7 dan Bab 8.

### 10.1 Unit test dan lint

**Perintah:** `npm test` lalu `npm run lint`

**Hasil:** `npm test` → **5 file, 37 passed (37)**. `npm run lint` → hanya **1 error lama** `no-floating-promises` di `src/main.ts`.

![Bab 10 - npm test dan npm run lint](screenshot/28.png)

### 10.2 Cek TypeScript

**Perintah:** `npx tsc --noEmit`

**Hasil:** tidak ada output, artinya tidak ada error TypeScript, termasuk setelah perubahan `prisma.service.ts`.

![Bab 10 - npx tsc --noEmit tanpa output](screenshot/29.png)

### 10.3 Coverage

**Perintah:** `npm run test:cov`

**Hasil:** **37 passed** dan tabel coverage tampil. `auth.service.ts` **100%**, `main.ts` **0%**.

![Bab 10 - npm run test:cov](screenshot/30.png)

Laporan HTML `coverage/index.html` dibuka di browser. `src/auth/strategies` dan `src/common/filters` bernilai **0%** karena hanya diuji lewat E2E, sesuai penjelasan dokumen.

![Bab 10 - coverage/index.html](screenshot/31.png)

### 10.4 E2E test dua kali

**Perintah:** `npm run test:e2e` dijalankan **dua kali** berturut-turut.

**Hasil:** kedua run **2 file, 32 passed (32)**. Run kedua tetap lolos, artinya test tidak meninggalkan data yang bentrok (misalnya email atau SKU duplikat).

![Bab 10 - npm run test:e2e dua kali, 32 passed](screenshot/32.png)

### 10.5 Prisma Studio: tidak ada sisa data E2E

**Perintah:** `npx prisma studio`

**Hasil:** tabel `User` (1), `Category` (1), dan `Product` (10) **tidak berisi data berawalan `e2e-`**. Data yang ada hanya data contoh yang dibuat sendiri untuk uji manual Bab 6 (kategori *Seed Bab 6* dan produk SD-xx).

![Bab 10 - Prisma Studio tanpa sisa data e2e](screenshot/33.png)

---

## Rekap Hasil

| Bab | Pengujian | Hasil | Screenshot |
|---|---|---|---|
| 1 | `npm test` kondisi awal | 4 failed (baseline) | 01 |
| 2 | `npm test -- service` | 24 passed | 02 |
| 3 | `npm test` | 37 passed | 03 |
| 3 | `npx tsc --noEmit`, `npm run lint` | tanpa error TS, 1 error lint lama | 04 |
| 4 | `npm run test:e2e` | 26 passed | 05 |
| 5 | `npm run test:cov` | tabel coverage tampil | 06 |
| 6 | `npm test` / `npm run test:e2e` | 37 passed / 32 passed | 07, 08 |
| 6 | REST Client `take=10` / `lowStock=true` / `take=101` | 200 / 200 / 400 | 09, 10, 11 |
| 6 | Demo `DEFAULT_TAKE` 21 lalu 20 | merah lalu hijau | 12, 13 |
| 7 | Migrasi index + pgAdmin | 2 CREATE INDEX, 4 index | 14, 15 |
| 7 | `npm test` / `npm run test:e2e` | 37 passed / 32 passed | 16, 17 |
| 8 | EXPLAIN ANALYZE sebelum index | Seq Scan + Sort | 18–21 |
| 8 | EXPLAIN ANALYZE sesudah index | Index Scan Backward / Index Only Scan | 22–25 |
| 8 | Query log + cek N+1 | SQL terlihat, `/categories` 1 query | 26, 27 |
| 10 | Cek akhir: test, lint, tsc, coverage | 37 passed, 1 error lint lama, tsc bersih | 28–31 |
| 10 | Cek akhir: E2E dua kali + Prisma Studio | 32 passed dua kali, tanpa sisa `e2e-` | 32, 33 |
