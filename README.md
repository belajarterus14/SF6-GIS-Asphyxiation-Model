# Pemodelan Kebocoran Gas SF₆ dan Risiko Asfiksia di Gedung GIS 150 kV

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/belajarterus14/SF6-GIS-Asphyxiation-Model/blob/main/SF6_GIS_Asphyxiation_Model.ipynb)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Model](https://img.shields.io/badge/model-first%20principle-green)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

Model komputasi berbasis **first principle** untuk memperkirakan konsekuensi kebocoran gas sulfur heksafluorida (SF₆) dari *Gas Insulated Switchgear* (GIS) 150 kV di dalam gedung. Model menggabungkan **model sumber lepasan gas kompresibel** (aliran tersedak/subsonik dan *blowdown* kompartemen) dengan **model neraca massa ruangan satu zona dan dua zona**. Hasilnya berupa profil konsentrasi SF₆ dan kadar oksigen di hall GIS, basement kabel, dan parit kabel, lalu dibandingkan dengan kriteria atmosfer kekurangan oksigen dan batas paparan kerja.

| | |
|---|---|
| **Nama** | Wildan Nurwanto |
| **NPM** | 2506564310 |
| **Program Studi** | Magister Teknik Kimia — Peminatan *Process Safety Management* |
| **Institusi** | Departemen Teknik Kimia, Fakultas Teknik, Universitas Indonesia |
| **Tugas** | UAS — Pemodelan Berbasis Python di Google Colab |

---

## Daftar Isi

1. [Gambaran Umum Model](#1-gambaran-umum-model)
   - 1.1 Alur perhitungan
   - 1.2 Mesin model
   - 1.3 Tujuan penggunaan
2. [Fitur dan Logika Pemilihan Skenario](#2-fitur-dan-logika-pemilihan-skenario)
3. [Instalasi dan Menjalankan di Google Colab](#3-instalasi-dan-menjalankan-di-google-colab)
4. [Konfigurasi Cepat (*Quick-Start*)](#4-konfigurasi-cepat-quick-start)
5. [Referensi Konfigurasi Input](#5-referensi-konfigurasi-input)
6. [Persamaan dan Metode Model](#6-persamaan-dan-metode-model)
7. [Output dan Interpretasi](#7-output-dan-interpretasi)
8. [Tabel Sifat dan Kriteria Bahaya SF₆](#8-tabel-sifat-dan-kriteria-bahaya-sf)
9. [Asumsi, Keterbatasan, dan Validasi](#9-asumsi-keterbatasan-dan-validasi)
10. [Referensi](#10-referensi)
11. [Pernyataan Penggunaan AI](#11-pernyataan-penggunaan-ai)

---

## 1. Gambaran Umum Model

Pada GIS 150 kV, SF₆ dipakai sebagai media isolasi sekaligus pemadam busur api, dan diisikan ke kompartemen logam bertekanan beberapa bar absolut. SF₆ murni bersifat inert, tetapi densitasnya sekitar **5 kali udara**, sehingga bila bocor ia cenderung **terakumulasi di zona terendah** (basement kabel, parit kabel, lubang inspeksi) dan mendesak oksigen. Gas ini tidak berwarna dan tidak berbau, sehingga atmosfer kekurangan oksigen tidak dapat dikenali tanpa alat ukur.

Dari sudut pandang *process safety*, skenario ini adalah *loss of primary containment* (LOPC) gas bertekanan di dalam bangunan tertutup, dengan konsekuensi utama asfiksia personel, khususnya di ruang terbatas (*confined space*).

### 1.1 Alur perhitungan

| Langkah | Proses | Bab notebook |
|---|---|---|
| 01 | Membaca `CONFIG` (lingkungan, kompartemen, geometri zona, ventilasi, kriteria bahaya) | 3 |
| 02 | Menghitung sifat fisik SF₆ (densitas, rasio densitas terhadap udara) | 4 |
| 03 | Menghitung inventori kompartemen dan laju bocor kronis | 5.1–5.2 |
| 04 | Menyimulasikan *blowdown* kompartemen (aliran tersedak, lalu subsonik) | 5.3 |
| 05 | Memvalidasi solver satu zona terhadap solusi analitik | 6 |
| 06 | Menyelesaikan model dua zona dan menguji kekekalan massa | 7 |
| 07 | Menjalankan skenario S1–S5, analisis bahaya, ventilasi minimum, dan waktu *purging* | 8–10 |
| 08 | Analisis sensitivitas, Monte Carlo, dan ekspor CSV | 11–13 |

### 1.2 Mesin model

| Mesin | Kegunaan | Kapan dipakai |
|---|---|---|
| **Single-zone** (ruang tercampur sempurna) | Pembanding klasik dan validasi analitik | Ruang besar dengan pencampuran baik; skenario S1 |
| **Dua zona** (zona bawah + hall) | Menangkap akumulasi gas berat di zona rendah | Basement kabel, parit kabel; skenario S2–S5 |

Untuk lepasan mendadak, persamaan *blowdown* kompartemen dan neraca massa dua zona diselesaikan **simultan** sebagai satu sistem ODE dengan `scipy.integrate.solve_ivp` (metode LSODA).

### 1.3 Tujuan penggunaan

- Penapisan (*screening*) konsekuensi kebocoran SF₆ di gedung GIS.
- Dasar kuantitatif untuk penempatan detektor O₂/SF₆, kapasitas ventilasi zona rendah, dan **waktu tunggu/purging sebelum personel masuk**.
- Bahan ajar penerapan model sumber lepasan dan model ventilasi (Crowl & Louvar) pada sektor ketenagalistrikan.

> Model ini adalah **pemodelan konsekuensi**, bukan penilaian risiko kuantitatif (QRA). Frekuensi kejadian tidak dihitung.

---

## 2. Fitur dan Logika Pemilihan Skenario

| Fitur | Keterangan |
|---|---|
| *Source term* bocor kronis | Dari laju bocor relatif tahunan (%/tahun) terhadap inventori total GIS |
| *Source term* lepasan mendadak | Aliran tersedak → subsonik melalui orifice, dengan penurunan tekanan kompartemen (*blowdown*) |
| Model ruang satu zona | Lengkap dengan faktor pencampuran tak ideal $k$ dan koreksi volume sumber |
| Model dua zona | Fraksi gas berat ke zona bawah $\phi$ dan pertukaran antarzona $\beta$ |
| Validasi otomatis | Uji solusi analitik dan uji neraca massa dengan `assert` (notebook berhenti bila gagal) |
| Analisis bahaya | SF₆ maks, O₂ min, waktu dan durasi melewati ambang 19,5/16/12/10% O₂ dan TLV 1.000 ppm |
| Analisis desain | Ventilasi minimum (bocor kronis) dan waktu *purging* zona bawah vs ACH |
| Sensitivitas & Monte Carlo | *One-at-a-time* + Monte Carlo 1.000 sampel dengan korelasi Spearman |
| Ekspor | Seluruh hasil ke CSV di folder `outputs/` |

### 2.1 Skenario bawaan

| Kode | Sumber | Zona bawah | Ventilasi hall |
|---|---|---|---|
| S1 | *Burst disc* kompartemen | — (hall, *single-zone*) | Normal |
| S2 | *Burst disc* kompartemen | Basement kabel | Normal |
| S3 | *Burst disc* kompartemen | Parit kabel | Normal |
| S4 | *Burst disc*, $\phi$ = 1 | Parit kabel | Gagal |
| S5 | Bocor kronis seluruh GIS | Parit kabel | Normal |

---

## 3. Instalasi dan Menjalankan di Google Colab

### 3.1 Perangkat lunak

Notebook hanya memakai pustaka yang sudah tersedia di Google Colab, jadi **tidak perlu instalasi tambahan**:

- Python ≥ 3.10
- NumPy, SciPy, pandas, Matplotlib (lihat `requirements.txt`)

### 3.2 Menjalankan notebook

**Cara 1 (disarankan):** klik tombol **Open in Colab** di bagian atas halaman ini, lalu pilih **Runtime → Run all**.

**Cara 2:** buka [Google Colab](https://colab.research.google.com), pilih **File → Upload notebook**, unggah `SF6_GIS_Asphyxiation_Model.ipynb`, lalu pilih **Runtime → Run all**.

**Cara 3 (lokal):**

```bash
git clone https://github.com/belajarterus14/SF6-GIS-Asphyxiation-Model.git
cd SF6-GIS-Asphyxiation-Model
pip install -r requirements.txt
jupyter notebook SF6_GIS_Asphyxiation_Model.ipynb
```

Waktu eksekusi seluruh notebook sekitar **30–60 detik**; sebagian besar untuk Monte Carlo. Notebook tidak membaca berkas eksternal apa pun. Hasil CSV ditulis ke folder relatif `outputs/` yang dibuat otomatis.

---

## 4. Konfigurasi Cepat (*Quick-Start*)

Semua input berada di satu sel `CONFIG` (Bab 3 notebook). Contoh: mengganti objek menjadi **lubang inspeksi kecil 2 × 1 × 1,5 m** dengan kompartemen lebih besar:

```python
CONFIG["trench"] = {"L": 2.0, "W": 1.0, "H": 1.5, "ACH": 0.0}
CONFIG["V_comp_m3"] = 1.5
CONFIG["P_fill_MPa_abs"] = 0.8
```

Setelah diubah, jalankan ulang seluruh notebook (**Runtime → Run all**). Salinan konfigurasi bawaan juga tersedia di [`contoh_input/config_default.json`](contoh_input/config_default.json).

---

## 5. Referensi Konfigurasi Input

### 5.1 Lingkungan

| Kunci | Bawaan | Arti |
|---|---|---|
| `T_amb_C` | 30,0 | Suhu lingkungan [°C] |
| `P_amb_Pa` | 101.325 | Tekanan atmosfer [Pa] |
| `x_O2_air` | 0,209 | Fraksi volume O₂ udara bersih [-] |

### 5.2 Kompartemen GIS (lepasan mendadak)

| Kunci | Bawaan | Arti / dasar |
|---|---|---|
| `P_fill_MPa_abs` | 0,70 | Tekanan pengisian [MPa abs]; katalog GIS 145/170 kV: 0,6 MPa gauge (Fuji Electric), 0,8 MPa abs (Siemens 8VN1) |
| `V_comp_m3` | 1,0 | Volume gas satu kompartemen PMT [m³] (asumsi) |
| `d_hole_mm` | 50 | Diameter ekuivalen bukaan *burst disc* [mm] (asumsi) |
| `Cd` | 0,61 | Koefisien buang orifice bertepi tajam (Crowl & Louvar, 2011) |

### 5.3 Bocor kronis

| Kunci | Bawaan | Arti / dasar |
|---|---|---|
| `m_GIS_total_kg` | 1.200 | Inventori SF₆ seluruh GIS [kg] (asumsi ±12 bay) |
| `leak_rate_pct_per_year` | 0,5 | Laju bocor relatif [%/tahun]; nilai standar ketatan IEC 62271-1 (0,5% dan 1%/tahun) |

### 5.4 Geometri dan ventilasi zona

| Kunci | Bawaan | Arti |
|---|---|---|
| `hall` | 40 × 12 × 9 m, 2 ACH | Hall GIS |
| `basement` | 40 × 12 × 3 m, 0,5 ACH | Basement kabel |
| `trench` | 20 × 1 × 1 m, 0 ACH | Parit kabel tanpa ventilasi |
| `ACH_hall_fail` | 0,2 | ACH hall saat ventilasi mekanis gagal (infiltrasi) |
| `k_mix` | 0,3 | Faktor pencampuran tak ideal (rentang 0,1–0,5) |
| `phi_lower` | 0,8 | Fraksi lepasan yang langsung masuk zona bawah |
| `beta_exchange_ACH` | 0,2 | Pertukaran udara zona bawah ↔ hall [1/jam, terhadap volume zona bawah] |

### 5.5 Waktu simulasi dan kriteria bahaya

| Kunci | Bawaan | Arti |
|---|---|---|
| `t_end_burst_s` | 7.200 | Durasi simulasi lepasan mendadak [s] |
| `t_end_chronic_s` | 1.209.600 | Durasi simulasi bocor kronis [s] (14 hari) |
| `O2_limits_pct` | [19,5; 16; 12; 10] | Ambang kadar O₂ [% vol] |
| `SF6_TLV_ppm` | 1.000 | TLV/PEL/REL-TWA SF₆ [ppm] |

### 5.6 Monte Carlo

| Kunci | Bawaan | Arti |
|---|---|---|
| `mc_N` | 1.000 | Jumlah sampel |
| `mc_seed` | 2026 | *Seed* acak (hasil dapat direproduksi) |

---

## 6. Persamaan dan Metode Model

### 6.1 Sifat gas (gas ideal)

$$\rho = \frac{P\,M}{R\,T}, \qquad m_{inv} = \frac{P_c\,V_c\,M}{R\,T}$$

### 6.2 Bocor kronis

$$\dot m_{leak} = \frac{F_{rel}}{100}\cdot\frac{m_{GIS}}{t_{tahun}}$$

### 6.3 Aliran gas melalui orifice (Crowl & Louvar, 2011)

Kriteria aliran tersedak:

$$\frac{P_a}{P} \le \left(\frac{2}{\gamma+1}\right)^{\frac{\gamma}{\gamma-1}}$$

Aliran tersedak:

$$\dot m = C_d A P\sqrt{\frac{\gamma M}{R T}\left(\frac{2}{\gamma+1}\right)^{\frac{\gamma+1}{\gamma-1}}}$$

Aliran subsonik:

$$\dot m = C_d A P\sqrt{\frac{2M}{RT}\frac{\gamma}{\gamma-1}\left[\left(\frac{P_a}{P}\right)^{2/\gamma} - \left(\frac{P_a}{P}\right)^{(\gamma+1)/\gamma}\right]}$$

### 6.4 *Blowdown* kompartemen (isotermal)

$$\frac{dm}{dt} = -\dot m(P), \qquad P = \frac{m R T}{M V_c}$$

### 6.5 Model ruang satu zona

$$V\frac{dC}{dt} = q_s - (kQ_v + q_s)\,C, \qquad q_s = \frac{\dot m}{\rho_{SF_6}}$$

Solusi analitik (sumber konstan) yang dipakai untuk validasi:

$$C(t) = \frac{q_s}{kQ_v + q_s}\left[1 - e^{-(kQ_v + q_s)t/V}\right]$$

### 6.6 Model dua zona

$$V_L\frac{dC_L}{dt} = \phi q_s(1 - C_L) - kQ_LC_L - Q_{ex}(C_L - C_U)$$

$$V_U\frac{dC_U}{dt} = (1-\phi)q_s + \phi q_s C_L - (kQ_U + q_s)C_U + Q_{ex}(C_L - C_U)$$

dengan $Q_{ex} = \beta V_L/3600$.

### 6.7 Kadar oksigen

$$x_{O_2} = 0{,}209\,(1 - C)$$

### 6.8 Ventilasi minimum dan waktu *purging*

$$Q_{v,min} = \frac{q_s(1 - C_{lim})}{k\,C_{lim}}, \qquad t_{purge} = \frac{V}{kQ_v}\ln\frac{C_0}{C_{lim}}$$

### 6.9 Monte Carlo

Delapan parameter tidak pasti ($P_c$, $V_c$, $d$, $V_L$, $\phi$, $\beta$, ACH hall, $k$) diambil acak dari distribusi uniform/log-uniform. Sensitivitas global dinilai dengan **korelasi peringkat Spearman** antara setiap input dan O₂ minimum.

---

## 7. Output dan Interpretasi

### 7.1 Hasil utama (parameter bawaan)

| Skenario | SF₆ maks [ppm] | O₂ min [%] | Durasi O₂ < 19,5% [menit] |
|---|---|---|---|
| S1 hall (*single-zone*) | ≈ 1.360 | 20,87 | 0 |
| S2 basement | ≈ 3.270 | 20,83 | 0 |
| S3 parit kabel | ≈ 210.000 | 16,50 | > 120 (belum pulih) |
| S4 parit, $\phi$ = 1, ventilasi hall gagal | ≈ 256.000 | 15,56 | > 120 (belum pulih) |
| S5 bocor kronis (parit) | ≈ 23 | 20,90 | 0 |

Monte Carlo (parit kabel, 1.000 sampel): **P(O₂ < 19,5%) ≈ 79%**, **P(O₂ < 16%) ≈ 20%**. Probabilitas ini kondisional, yaitu *jika* lepasan mendadak terjadi.

### 7.2 Temuan kunci

1. Satu kompartemen PMT (±35 kg SF₆ yang dapat terlepas) mengosongkan diri dalam **±17 detik**, sehingga dari sudut pandang ruangan berperilaku seperti lepasan seketika.
2. Asumsi **ruang tercampur sempurna** di hall memberi gambaran yang terlalu optimistis. Bahaya sesungguhnya ada di **zona rendah**.
3. **Basement besar** melampaui TLV tetapi O₂ tetap aman. **Parit kabel sempit tanpa ventilasi** mengalami defisiensi O₂ yang bertahan berjam-jam.
4. **Ventilasi hall hampir tidak melindungi parit kabel.** Zona rendah memerlukan detektor di titik terendah, ventilasi isap level lantai, dan prosedur masuk ruang terbatas.
5. Volume zona bawah adalah pengendali paling dominan (Spearman ρ ≈ +0,86 terhadap O₂ minimum).

### 7.3 Berkas CSV (`outputs/`)

| Berkas | Isi |
|---|---|
| `blowdown_kompartemen.csv` | Massa, tekanan, dan laju lepasan kompartemen vs waktu |
| `S1_hall_single_zone.csv` … `S5_parit_bocor_kronis.csv` | Riwayat waktu konsentrasi SF₆ dan O₂ per zona |
| `ringkasan_bahaya.csv` | Tabel ringkasan bahaya seluruh skenario |
| `monte_carlo.csv` | Input acak dan output setiap sampel Monte Carlo |

Folder `outputs/` di repositori ini berisi hasil eksekusi dengan `CONFIG` bawaan.

---

## 8. Tabel Sifat dan Kriteria Bahaya SF₆

### 8.1 Sifat fisik

| Besaran | Nilai | Sumber |
|---|---|---|
| Massa molar | 146,055 g/mol | NIST Chemistry WebBook |
| Rasio kalor spesifik $\gamma$ | ≈ 1,098 (≈ 20 °C, 1 atm) | Air Liquide Gas Encyclopedia |
| Densitas pada 30 °C, 1 atm | ≈ 5,87 kg/m³ (≈ 5 × udara) | Dihitung (gas ideal) |
| Sifat | Tidak berwarna, tidak berbau, asfiksian sederhana | NIOSH Pocket Guide |

### 8.2 Kriteria bahaya

| Kriteria | Nilai | Sumber |
|---|---|---|
| Atmosfer kekurangan oksigen | O₂ < 19,5% | OSHA 29 CFR 1910.146 |
| Pusing, waktu reaksi melambat | O₂ < 16% | LBNL EHS |
| Kehilangan kesadaran mungkin terjadi | O₂ < 12% | LBNL EHS |
| Tidak mampu bergerak, tidak sadar | O₂ < 10% | LBNL EHS |
| Batas paparan kerja SF₆ (TWA) | 1.000 ppm | OSHA PEL / NIOSH REL / ACGIH TLV |

### 8.3 Catatan interpretasi

- TLV 1.000 ppm adalah rata-rata 8 jam; di sini dipakai sebagai ambang penapisan konservatif. NIOSH tidak menetapkan IDLH untuk SF₆.
- SF₆ komersial dapat mengandung pengotor dan, setelah terkena busur api, membentuk produk dekomposisi yang jauh lebih toksik. Produk dekomposisi **tidak** dimodelkan di sini.

---

## 9. Asumsi, Keterbatasan, dan Validasi

### 9.1 Asumsi

1. Gas ideal (faktor kompresibilitas SF₆ ≈ 0,99 pada kondisi ruangan).
2. *Blowdown* isotermal.
3. Setiap zona tercampur sempurna secara internal.
4. $\phi$ dan $\beta$ adalah parameter empiris; ketidakpastiannya ditangani dengan sensitivitas dan Monte Carlo.
5. Dimensi gedung, inventori, dan diameter bukaan adalah **nilai tipikal**, bukan data gardu induk tertentu.

### 9.2 Keterbatasan

- Stratifikasi di dalam satu zona tidak ditangkap, sehingga konsentrasi di dasar parit bisa lebih tinggi dari hasil model.
- Tidak menyelesaikan medan aliran 3D. Desain detail sebaiknya diverifikasi dengan CFD atau model gas berat.
- Produk dekomposisi SF₆ dan efek termal tidak dimodelkan.
- Bukan QRA, karena frekuensi kejadian tidak dihitung.

### 9.3 Validasi dan verifikasi

| Uji | Hasil |
|---|---|
| Solver satu zona vs solusi analitik | Galat relatif maksimum ≈ 10⁻¹² |
| Kekekalan massa model dua zona | Galat relatif maksimum ≈ 10⁻¹⁵ |
| Transisi aliran tersedak → subsonik | Terjadi pada rasio tekanan kritis (≈ 0,585, yaitu P ≈ 1,73 bar abs) |

---

## 10. Referensi

1. Crowl, D. A., & Louvar, J. F. (2011). *Chemical Process Safety: Fundamentals with Applications* (3rd ed.). Pearson Prentice Hall.
2. Center for Chemical Process Safety (CCPS). (1999). *Guidelines for Consequence Analysis of Chemical Releases*. AIChE.
3. Heinsohn, R. J., & Cimbala, J. M. (2003). *Indoor Air Quality Engineering*. Marcel Dekker.
4. Keil, C. B., Simmons, C. E., & Anthony, T. R. (Eds.). (2009). *Mathematical Models for Estimating Occupational Exposure to Chemicals* (2nd ed.). AIHA Press.
5. IEC 62271-203:2022. *High-voltage switchgear and controlgear — Part 203: AC gas-insulated metal-enclosed switchgear for rated voltages above 52 kV*.
6. IEC 62271-1:2017. *High-voltage switchgear and controlgear — Part 1: Common specifications for alternating current switchgear and controlgear*.
7. OSHA. *29 CFR 1910.146 — Permit-required confined spaces*.
8. Regulation (EU) 2024/573 on fluorinated greenhouse gases. https://eur-lex.europa.eu/eli/reg/2024/573/oj
9. NIST Chemistry WebBook — Sulfur hexafluoride. https://webbook.nist.gov/cgi/cbook.cgi?ID=C2551624
10. Air Liquide Gas Encyclopedia — Sulfur hexafluoride. https://encyclopedia.airliquide.com/sulfur-hexafluoride
11. OSHA Occupational Chemical Database — Sulfur hexafluoride. https://www.osha.gov/chemicaldata/325
12. NIOSH Pocket Guide to Chemical Hazards — Sulfur hexafluoride. https://www.cdc.gov/niosh/npg/npgd0576.html
13. LBNL EHS — Oxygen deficiency hazards and asphyxiation. https://ehs.lbl.gov/service/chemical-lab-safety/oxygen-deficiency-hazards-and-asphyxiation/
14. EIGA. (2018). *Doc 44/18: Hazards of Oxygen-Deficient Atmospheres*.
15. Myhre, G., dkk. (2013). Anthropogenic and Natural Radiative Forcing. Dalam *Climate Change 2013: The Physical Science Basis* (IPCC AR5 WG I). Cambridge University Press.
16. Fuji Electric. *SF6 Gas Insulated Switchgear 72.5–145 kV* (katalog). https://www.fujielectric.com/products/transmission_distribution/box/doc/06B1-E-0020.pdf
17. Siemens Energy. (2020). *8VN1 Blue GIS — up to 145 kV* (brosur).
18. Virtanen, P., dkk. (2020). SciPy 1.0. *Nature Methods*, 17, 261–272.
19. Harris, C. R., dkk. (2020). Array programming with NumPy. *Nature*, 585, 357–362.
20. McKinney, W. (2010). Data structures for statistical computing in Python. *Proc. 9th Python in Science Conf.*, 56–61.
21. Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering*, 9(3), 90–95.
22. Riezqa. *3D Gas Dispersion Model* (rujukan struktur repositori). https://github.com/riezqa/3DGasDispersionModel

---

## 11. Pernyataan Penggunaan AI

Kode, notebook, dan README di repositori ini disusun dengan bantuan asisten AI (Claude, Anthropic), sesuai izin dosen untuk menggunakan AI dalam pembuatan kode dan README. Pemilihan topik dan arah model ditentukan oleh penulis. Penulis bertanggung jawab penuh atas isi dan interpretasi model ini.

---

## Struktur Repositori

```
SF6-GIS-Asphyxiation-Model/
├── SF6_GIS_Asphyxiation_Model.ipynb   # notebook utama (Run All di Colab)
├── README.md                          # dokumentasi ini
├── requirements.txt                   # dependensi Python
├── LICENSE                            # lisensi MIT
├── contoh_input/
│   └── config_default.json            # salinan CONFIG bawaan
└── outputs/                           # contoh hasil (CSV) dari CONFIG bawaan
```

## Lisensi

Dirilis di bawah lisensi MIT. Lihat berkas [LICENSE](LICENSE).
