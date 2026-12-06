# testing-todoflow-mcp

Repositori ini digunakan untuk menguji alur kerja TodoFlow, mulai dari membuka issue hingga meninjau perubahan pada branch kerja.

## Pengujian TEST-2

Issue `TEST-2` menggunakan pembaruan README untuk menguji alur tersebut.

1. Pastikan branch aktif sesuai dengan branch kerja pada issue.
2. Periksa isi perubahan dengan `git diff -- README.md` dan cek spasi dengan `git diff --check`.
3. Biarkan perubahan di working tree agar orkestrator TodoFlow dapat membuat commit dan meneruskan issue ke tahap review.
