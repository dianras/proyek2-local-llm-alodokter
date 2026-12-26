# Panduan Deployment Lokal via Ollama (Anggota 3)

Ollama 100% gratis dan berjalan lokal di Windows, macOS, maupun Linux.

## Langkah Menjalankan Model Hasil Fine-Tuning

1. Instal Ollama dari situs resmi: https://ollama.com/download
2. Salin file model `.gguf` hasil konversi dari Anggota 2 ke folder `deployment/` ini (misalnya `qwen2.5-1.5b-alodokter-q4_k_m.gguf`).
3. Sesuaikan nama file pada baris `FROM` di `deployment/Modelfile` jika berbeda.
4. Buat model lokal di Ollama:
   ```bash
   cd deployment
   ollama create alodokter-qwen -f Modelfile
   ```
5. Jalankan model secara lokal lewat terminal (CLI):
   ```bash
   ollama run alodokter-qwen
   ```
6. *(Opsional untuk perbandingan baseline Anggota 4)* Jalankan model dasar Qwen sebelum fine-tuning:
   ```bash
   ollama run qwen2.5:1.5b
   ```
