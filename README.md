# testing-todoflow-mcp

Repositori ini digunakan untuk menguji alur kerja TodoFlow, mulai dari membuka issue hingga meninjau perubahan pada branch kerja.

## Pengujian TEST-4

Issue `TEST-4` memperbarui `README.md` secara langsung (in-place) pada branch aktif `main` untuk memverifikasi alur kerja TodoFlow MCP.

1. Pastikan branch aktif adalah `main` dan tidak ada branch baru yang dibuat.
2. Periksa perubahan dengan `git diff -- README.md` serta validasi whitespace dengan `git diff --check`.
3. Biarkan file yang dimodifikasi tetap uncommitted di working tree untuk ditinjau dan di-commit secara manual oleh developer.
