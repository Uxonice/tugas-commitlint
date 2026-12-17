# Contributing Guide

Panduan ini menetapkan standar penggunaan Git untuk menjaga konsistensi riwayat perubahan, keterlacakan isu, dan efisiensi kolaborasi pada proyek berbasis **Node.js / JavaScript** (dengan tooling Git, Husky, commitlint, lint-staged, dan GitHub Actions).

## 1. Branch Convention

Format penamaan branch yang berlaku adalah:

```text
<type>/<short-description>
# atau dengan nomor tiket:
<type>/<ticket-number>-<short-description>
```

| Prefix | Kegunaan | Contoh |
| :--- | :--- | :--- |
| eature/ | Pengembangan fitur baru | eature/201-product-search |
| ix/ | Perbaikan bug non-darurat | ix/product-detail-price |
| hotfix/ | Perbaikan darurat pada produksi | hotfix/payment-gateway-down |
| efactor/ | Perbaikan struktur kode tanpa ubah perilaku | efactor/order-service |
| docs/ | Perubahan dokumentasi | docs/contributing-guide |
| 	est/ | Penambahan atau perbaikan pengujian | 	est/checkout-flow |
| chore/ | Pemeliharaan konfigurasi dan dependensi | chore/update-dependencies |

Aturan penulisan branch:
- Seluruh nama branch menggunakan huruf kecil semua.
- Pemisah kata menggunakan tanda hubung (-), bukan spasi atau underscore (_).
- Deskripsi singkat dan jelas (maksimal sekitar 50 karakter).
- Selalu buat branch baru dari branch main terbaru.

Contoh benar vs salah:
- Benar: eature/101-hello-world, ix/cart-total-calculation, docs/api-reference
- Salah: Budi_TambahFitur, ix bug, 
ewbranch

## 2. Commit Convention (Conventional Commits)

Setiap pesan commit wajib mengikuti spesifikasi **Conventional Commits** dan divalidasi otomatis menggunakan commitlint + Husky:

```text
<type>(<scope>): <subject>

[optional body - dipisah satu baris kosong, maks. 72 karakter per baris]

[optional footer - mis. Closes #123]
```

Daftar tipe commit yang diizinkan:
- eat: penambahan fitur baru
- ix: perbaikan bug
- docs: perubahan dokumentasi
- style: perbaikan format kode tanpa mengubah logika
- efactor: restrukturisasi kode tanpa mengubah fitur/bug
- perf: peningkatan performa
- 	est: penambahan atau pembaruan unit/integration test
- uild: perubahan sistem build atau dependensi eksternal
- ci: perubahan konfigurasi CI/CD
- chore: tugas pemeliharaan rutin
- evert: pembatalan commit sebelumnya

Aturan penulisan commit:
- subject diawali huruf kecil (lower-case), menggunakan kata kerja imperatif (dd, bukan dded/dds), maksimal 50 karakter (batas keras header 72 karakter), dan tidak diakhiri tanda titik.
- Satu commit hanya mencakup satu perubahan atomik yang logis.

Contoh benar vs salah:
- Benar: eat(auth): add jwt refresh token mechanism, ix(cart): correct total when discount applied, docs(readme): update installation steps
- Salah: update file, ix bug, wip, sdf, inal2

## 3. Standar Pull Request (PR)

- Judul PR mengikuti format Conventional Commits (<type>(<scope>): <subject>).
- Ukuran perubahan ideal kurang dari 400 baris agar mudah ditinjau; pecah perubahan besar menjadi beberapa PR kecil.
- Setiap PR wajib mengisi template deskripsi (Deskripsi, Perubahan, Tipe Perubahan, Checklist, dan Referensi Issue seperti Closes #123).
- PR wajib lulus pengecekan CI dan disetujui minimal 1 reviewer sebelum digabung.
- Gunakan strategi **Squash and merge** ke main, kemudian hapus branch fitur setelah merge selesai.

## 4. Standar Code Review

Tanggung jawab reviewer meliputi pemeriksaan logika dan kebenaran (bukan sekadar gaya yang sudah ditangani linter), penyampaian komentar yang konstruktif serta spesifik, dan respons kurang dari 24 jam kerja. Tanggung jawab author meliputi self-review sebelum meminta review, menanggapi seluruh komentar, serta tidak melakukan merge sebelum disetujui.

Konvensi label komentar review:
- locking: masalah penting yang wajib diperbaiki sebelum merge.
- 
it: saran perbaikan kecil yang bersifat opsional.
- question: permintaan klarifikasi terhadap implementasi.
- praise: apresiasi untuk solusi kode yang bersih dan baik.

## 5. Alur Kerja (Workflow)

1. Perbarui branch utama: git checkout main && git pull origin main
2. Buat branch kerja baru: git checkout -b <type>/<short-description>
3. Kerjakan perubahan dengan commit kecil dan atomik.
4. Pastikan validasi commitlint dan pengujian lokal lulus.
5. Unggah branch ke remote: git push -u origin <branch>
6. Buat Pull Request ke main menggunakan template PR.
7. Lakukan review dan perbaiki seluruh catatan locking:.
8. Gabungkan PR via **Squash and merge**, lalu hapus branch remote dan lokal (git branch -d <branch>).

## 6. Hal yang Dilarang

- Melakukan git push langsung ke branch main.
- Menulis pesan commit yang tidak deskriptif (wip, 	est, update, sdf).
- Melakukan commit berkas rahasia, kredensial, .env, atau direktori 
ode_modules/.
- Melakukan git rebase pada branch yang sudah di-push dan dipakai bersama oleh anggota tim lain.