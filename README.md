# Deteksi Lowongan Kerja Palsu: aplikasi Streamlit

Web: https://deteksi-lowongan-palsu-kel5.streamlit.app/

Video demo: https://youtu.be/N1rTTrT_pBE

Aplikasi demo Final Project Data Mining, Kelompok 5 (dataset EMSCAD, teks + tabular).
Repo ini hanya berisi aplikasi dan berkas yang dibutuhkannya; kode penelitian ada di repo kelompok.

- Aplikasi dibuat: 13 Desember 2026
- Dipublikasikan di repo ini: 16 Desember 2026

## Panduan

- [Panduan aplikasi](panduan/Panduan_Aplikasi.pdf): cara memakai aplikasi dan kaitan tiap halaman dengan bagian laporan.
- [Panduan demo Skenario 4](panduan/Panduan_Demo.pdf): langkah mengulang demo S4 beserta hasil yang seharusnya terlihat.

## Anggota

| Skenario | PIC | NRP |
|---|---|---|
| S1 | Jasmine Putri Alesyah | 5025231303 |
| S2 | Ahmad Fadhilah Mappisara | 5025221195 |
| S3 | Ignatius Devon Andri Putra | 5025231159 |
| S4 | Muhammad Aditya Handrian | 5025231292 |
| S5 | Muhammad Davin Aulia Risky | 5025231275 |

## Menjalankan (Python 3.11)

```bash
pip install -r requirements.txt
streamlit run app/streamlit_app.py
```

## Isi

| Path | Isi |
|---|---|
| `app/streamlit_app.py` | Tampilan: Ringkasan, Cek lowongan, Hasil per skenario, Evaluasi akhir, Uji McNemar, Data dan EDA |
| `app/core.py`, `app/demo_models.py` | Logika aplikasi dan resep model |
| `common.py`, `config.yaml` | Fitur dan pengaturan bersama dari repo kelompok |
| `models/` | Model yang sudah dilatih di data train (dikompresi) |
| `results/`, `preds/` | Metrik dan prediksi tiap varian |
| `laporan/tabel/` | Tabel ringkasan SHAP, LIME, dan analisis kesalahan untuk halaman Evaluasi akhir |
| `data/` | Split train/val/test |
| `panduan/` | Panduan aplikasi dan panduan demo (PDF) |

Pemilihan model memakai data validasi; evaluasi akhir menggunakan test set. Sumber data: Kaggle "Real or Fake: Fake Job Posting Prediction" (EMSCAD).
