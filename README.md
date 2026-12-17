# Prediksi Keselamatan Penumpang Titanic

Mini project Praktikum 12, Pembelajaran Mesin (INF10037).

## Tujuan
Memprediksi peluang selamat penumpang Titanic dengan Random Forest.

## Instalasi
    pip install -r requirements.txt

## Cara Menjalankan
    python train_titanic.py
    python -m streamlit run app_streamlit.py

## Sumber Data
Dataset Titanic dari repositori ageron/handson-ml2.

## Hasil (Akurasi CV 5-fold)
| Model | Akurasi |
|---|---|
| Baseline | 0,616 |
| Random Forest | 0,822 |

## Keterbatasan
Model hanya mempelajari pola data historis. Prediksinya bukan kepastian.
