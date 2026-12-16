# Deteksi Lowongan Kerja Palsu: aplikasi Streamlit

Web: https://deteksi-lowongan-palsu-kel5.streamlit.app/

Aplikasi demo Final Project Data Mining, Kelompok 5 (dataset EMSCAD, teks + tabular).
Repo ini hanya berisi aplikasi dan berkas yang dibutuhkannya; kode penelitian ada di repo kelompok.

- Aplikasi dibuat: 13 Desember 2026
- Dipublikasikan di repo ini: 16 Desember 2026

## Menjalankan (Python 3.11)

```bash
pip install -r requirements.txt
streamlit run app/streamlit_app.py
```

## Isi

| Path | Isi |
|---|---|
| `app/streamlit_app.py` | Tampilan: Ringkasan, Cek lowongan, Hasil per skenario, Uji McNemar, Data dan EDA |
| `app/core.py`, `app/demo_models.py` | Logika aplikasi dan resep model |
| `common.py`, `config.yaml` | Fitur dan pengaturan bersama dari repo kelompok |
| `models/` | Model yang sudah dilatih di data train (dikompresi) |
| `results/`, `preds/` | Metrik dan prediksi tiap varian |
| `data/` | Split train/val/test |

Semua angka di aplikasi berasal dari data validasi. Sumber data: Kaggle "Real or Fake: Fake Job Posting Prediction" (EMSCAD).
