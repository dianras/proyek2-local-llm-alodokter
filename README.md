# Proyek 2 — Fine-Tuning Local LLM: Chatbot Medis Edukatif (Alodokter QnA)

Repositori proyek kelompok fine-tuning Local Large Language Model (LLM) untuk membangun asisten edukasi kesehatan berbahasa Indonesia yang dijalankan secara lokal menggunakan **Ollama**.

## Spesifikasi Teknis
- **Studi Kasus:** Chatbot Medis Edukatif (Tanya-Jawab Kesehatan Umum Bahasa Indonesia)
- **Sumber Dataset:** [`agufsamudra/alodokter-qna`](https://huggingface.co/datasets/agufsamudra/alodokter-qna) (Lisensi Apache-2.0)
- **Backbone Model:** `Qwen/Qwen2.5-1.5B-Instruct`
- **Metode Fine-Tuning:** QLoRA 4-bit (Unsloth / LLaMA-Factory)
- **Deployment Lokal:** Ollama (format GGUF, berjalan offline di laptop/PC)

## Pembagian Peran Kelompok (Tim 3 Orang)

| Peran di Panduan | Anggota | Tanggung Jawab Utama |
| :--- | :--- | :--- |
| **Anggota 1 (Data Engineer) & Anggota 4 (Tech Writer & QA)** | `[Nama Anggota 1/4]` | Kurasi, cleaning, EDA, konversi JSONL ChatML, evaluasi Before vs After, dan penyusunan dokumen laporan tutorial |
| **Anggota 2 (ML/Fine-Tuning Engineer)** | `[Nama Anggota 2]` | Konfigurasi QLoRA (Unsloth/LLaMA-Factory), proses training, pemantauan kurva loss, dan ekspor adapter/GGUF |
| **Anggota 3 (Deployment & Integration Specialist)** | `[Nama Anggota 3]` | Integrasi file GGUF ke Ollama lokal (`Modelfile`), pengujian inferensi lokal, dan antarmuka demo |

## Struktur Repositori

```text
.
├── data/
│   ├── dataset_info.json      # Konfigurasi format ChatML untuk LLaMA-Factory
│   ├── train.jsonl            # Dihasilkan dari notebook Fase 1 (90% / 1.350 data)
│   ├── val.jsonl              # Dihasilkan dari notebook Fase 1 (10% / 150 data)
│   ├── test_prompts.csv       # 15 prompt uji unseen untuk QA Before vs After
│   ├── cleaning_audit.csv     # Log jumlah baris tiap tahap pembersihan
│   ├── eda_summary.csv        # Statistik panjang teks hasil EDA
│   └── eda_alodokter.png      # Grafik EDA untuk laporan
├── notebooks/
│   └── 01_data_prep_alodokter.ipynb   # Notebook Google Colab Fase 1 (Data Prep & EDA)
├── deployment/
│   ├── Modelfile              # Konfigurasi Ollama + template chat Qwen 2.5
│   └── README_DEPLOY.md       # Panduan menjalankan model lokal di Ollama
├── .gitignore
└── README.md
```

## Alur Replikasi

1. **Fase 1 — Persiapan Dataset (Google Colab):**
   Buka `notebooks/01_data_prep_alodokter.ipynb` di Google Colab, jalankan seluruh sel berurutan, lalu masukkan file hasil ekspor (`train.jsonl`, `val.jsonl`, `test_prompts.csv`, `cleaning_audit.csv`, `eda_summary.csv`, `eda_alodokter.png`) ke folder `data/`.
2. **Fase 2 — Fine-Tuning QLoRA (Anggota 2):**
   Latih `Qwen/Qwen2.5-1.5B-Instruct` menggunakan `data/train.jsonl` dan `data/val.jsonl` di Unsloth atau LLaMA-Factory, lalu ekspor ke format GGUF (mis. `q4_k_m`).
3. **Fase 3 — Deployment Lokal & QA (Anggota 3 & 4):**
   Ikuti `deployment/README_DEPLOY.md` untuk memuat file `.gguf` ke Ollama, lalu uji 15 prompt dari `data/test_prompts.csv` pada *base model* (`qwen2.5:1.5b`) dan model hasil fine-tuning (`alodokter-qwen`).

> **Disclaimer:** Model ini dibangun untuk keperluan edukasi akademis dan bukan pengganti konsultasi, diagnosis, maupun resep dari dokter profesional.
