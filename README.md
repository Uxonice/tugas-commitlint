# Tugas Commitlint & Standar Git - E41251601

Proyek implementasi standar penggunaan Git untuk Pertemuan Minggu ke-10 mata kuliah **Standarisasi Coding**.

## Teknologi
- Node.js & npm
- Git & GitHub
- Husky (Git Hooks)
- commitlint (`@commitlint/cli` & `@commitlint/config-conventional`)
- lint-staged

## Menjalankan Validasi Lokal
```bash
npm install
git commit -m "update file"                                        # Akan DITOLAK oleh commitlint
git commit -m "feat(test): add test file for commitlint validation" # Akan DITERIMA
```

## Panduan Kontribusi
Lihat [CONTRIBUTING.md](./CONTRIBUTING.md) untuk standar penamaan branch, commit message, Pull Request, dan code review.
