# Rekomendasi Hewan Kurban untuk Pembeli (Greedy dan Dynamic Programming)

Program terminal untuk mata kuliah Desain dan Analisis Algoritma. Model: knapsack dengan stok terbatas
(pembeli boleh membeli beberapa ekor dari kode yang sama, selama stok ada dan uang cukup).
Python 3.8 atau lebih baru. DP, Greedy, dan uji.py tidak memerlukan library tambahan.
benchmark.py memakai scipy hanya untuk pembanding ILP (opsional: pip install scipy).

## Cara menjalankan (di sebagian sistem gunakan python3)
    python kurban_dp.py            (lalu ketik uang, misalnya 28jt)
    python kurban_dp.py --trace
    python kurban_greedy.py
    python benchmark.py            (lengkap, sekitar 1-3 menit)
    python benchmark.py --cepat    (singkat untuk demo, sekitar 30 detik)
    python bench30.py             (30 pengulangan per konfigurasi, hasil ke CSV)
    python uji.py                  (harapan: 39 dari 39 lulus)
    python uji.py --folder versi_awal   (harapan: 7 dari 13 lulus)
    python uji.py --id TC-I05 TC-F05 TC-E01

Format uang: 28000000, 28.000.000, Rp28.000.000, 28jt, 28,5jt, 28.5jt.
Katalog dan stok ada pada variabel KATALOG di kedua program (kode, jenis, harga, bobot, stok).
