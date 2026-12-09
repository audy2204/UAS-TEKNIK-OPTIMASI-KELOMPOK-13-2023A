# Optimasi Penugasan Armada dan Penjadwalan Baterai EV

**UAS Take-Home Case Study — Teknik Optimasi (Semester Gasal 2026/2027)**

**Kelompok 13** · Data Tahap 2: `Data_4` (Baterai_4) · 
**Skenario 4: pengetatan ambang batas aman kapasitas menjadi 75%**

## Deskripsi
Sebuah perusahaan logistik mengoperasikan empat paket baterai kendaraan listrik dengan tingkat penuaan berbeda. Proyek ini menyelesaikan dua masalah optimasi secara berurutan:

1. **Tahap 1 — Assignment Problem.** Menugaskan 4 baterai ke 4 rute pengiriman dengan total biaya operasional minimum (Metode Hungarian).
2. **Tahap 2 — Integer Linear Programming.** Menentukan siklus penggantian dan mode pengisian (Normal/Fast Charging) Baterai_4 selama 150 siklus agar kapasitas selalu di atas batas aman dengan biaya siklus hidup minimum.

Setiap tahap dikerjakan pada kondisi normal (**A**) dan kondisi Skenario 4 (**B**), lalu dibandingkan.
| Bagian | Kondisi normal (A) | Skenario 4 (B) |
|---|---|---|
| Tahap 1 | Matriks biaya asli | Penalti +15% pada baterai dengan laju degradasi di atas median armada |
| Tahap 2 | Kapasitas ≥ 70%, penggantian ≤ 2 kali | Kapasitas ≥ 75%, penggantian ≤ 3 kali |

## Ringkasan Hasil

**Tahap 1 (biaya dalam ribu Rupiah)**

| | Z₁ | Keterangan |
|---|---|---|
| 1A | 750,00 | Baterai_1 dan Baterai_3 melayani Rute_C/D; Baterai_2 dan Baterai_4 melayani Rute_A/B |
| 1B | 794,25 | ΔZ₁ = +44,25 (+5,90%), setara 15% × (170 + 125) |

Matriks 1A memiliki 4 solusi optimal berbiaya sama (tie), sehingga perubahan pasangan Baterai_2 dan Baterai_4 pada 1B bukan penghematan, melainkan efek pemilihan solver.

**Tahap 2 (Baterai_4, T = 150)**

| | 2A | 2B |
|---|---|---|
| Siklus penggantian | 75 | 78 |
| Fast Charging | 60 siklus | 57 siklus |
| Kapasitas minimum | 70,12% | 75,03% |
| Total biaya Z₂ | 7.780,94 | 7.842,92 |

ΔZ₂ = +61,98 (+0,80%). Seluruh kenaikan berasal dari ambang 75%, bukan dari tambahan kuota penggantian. Analisis sensitivitas ambang menunjukkan biaya melonjak pada ambang 80% (dua penggantian, +1.971,46 atau +25,3% dari 2A).

## Metode

- **Tahap 1:** Metode Hungarian ditulis eksplisit (reduksi baris-kolom, penutupan nol, penyesuaian) dan diverifikasi dengan `scipy.optimize.linear_sum_assignment`. Seluruh 24 permutasi dienumerasi untuk mendeteksi solusi optimal alternatif.
- **Tahap 2:** model ILP dengan variabel biner penggantian (`y_t`) dan Fast Charging (`z_t`) serta variabel kontinu kapasitas (`C_t`). Dinamika kapasitas dilinearkan dengan Big-M (M = 100) dan ditambah satu pertidaksamaan pengetat `C_t ≥ 100 − M(1 − y_t)` agar reset ke 100% tepat saat penggantian. Diselesaikan dengan `scipy.optimize.milp` (HiGHS), lalu diverifikasi dengan simulasi ulang dinamika kapasitas dan biaya.
- **Sensitivitas:** besar penalti Tahap 1 (0–50%) dan ambang batas Tahap 2 (70–85%).
