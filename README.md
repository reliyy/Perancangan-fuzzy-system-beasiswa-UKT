# Sistem Fuzzy Mamdani – Kelayakan Penerima Beasiswa UKT

Proyek ini berisi rancangan, implementasi, hasil perhitungan, gambar, dan laporan desain sistem fuzzy untuk menentukan kelayakan penerima beasiswa UKT berdasarkan **IPK** dan **penghasilan orang tua**. Metode yang digunakan adalah **Mamdani min–max dengan defuzzifikasi centroid**.

Proyek sudah dikonversi menjadi proyek _data science_ berbasis Jupyter Notebook yang dapat dijalankan dari atas ke bawah. Seluruh logika, perhitungan, variabel, dan keluaran asli dipertahankan. Notebook utama berada di `notebooks/main_project.ipynb` dan dapat dijalankan ulang untuk mereproduksi seluruh tabel, gambar, CSV, dan Excel.

## Struktur Proyek

```text
fuzzy-beasiswa-ukt - Copy/
├── notebooks/
│   └── main_project.ipynb          # Notebook utama (analisis, model fuzzy, evaluasi, kesimpulan)
├── data/
│   └── beasiswa_ukt.xlsx           # Dataset 50 mahasiswa (M01–M50)
├── src/                            # Cadangan skrip Python asli (tetap dapat dijalankan)
│   ├── beasiswa_ukt_fuzzy.py       # Mesin inferensi fuzzy Mamdani + CLI
│   ├── buat_gambar.py              # Pembuat 9 gambar
│   ├── buat_excel.py               # Pembuat hasil Excel & CSV
│   ├── buat_laporan.py             # Penyusun laporan DOCX
│   ├── laporan_util.py
│   └── laporan_bagian_a.py s.d. laporan_bagian_d.py
├── gambar/                         # 9 gambar hasil (PNG)
├── hasil_beasiswa_ukt.xlsx         # Hasil 50 mahasiswa (sheet Hasil, Peringkat, Ringkasan)
├── hasil_beasiswa_ukt.csv          # Hasil 50 mahasiswa (CSV UTF-8)
├── laporan_desain_fuzzy_beasiswa_ukt.docx
├── laporan_desain_fuzzy_beasiswa_ukt.pdf
├── requirements.txt                # Daftar pustaka Python
└── README.md
```

## Isi Notebook (`notebooks/main_project.ipynb`)

Notebook disusun mengikuti alur standar proyek data science dan diberi penjelasan Markdown berbahasa Indonesia:

| Bagian | Isi |
|---|---|
| 1. Project Title & Description | Judul, ringkasan proyek, komponen sistem, cara menjalankan |
| 2. Import Libraries | Impor `numpy`, `pandas`, `matplotlib`, `openpyxl`, dan modul standar |
| 3. Dataset Loading | Membaca `data/beasiswa_ukt.xlsx` dengan path relatif |
| 4. Data Understanding | Melihat struktur data, tipe data, nilai hilang, duplikasi, rentang ID |
| 5. Data Cleaning & Preprocessing | Menyalin data, merapikan nama kolom `ID`, `IPK`, `Penghasilan`, memeriksa semesta |
| 6. Exploratory Data Analysis (EDA) | Statistik deskriptif dan korelasi Pearson IPK–penghasilan |
| 7. Data Visualization | Pengaturan gaya grafik global dan histogram sebaran data |
| 8. Main Algorithm / Model Implementation | Fungsi keanggotaan segitiga/trapesium, kelas himpunan & variabel fuzzy, definisi variabel, 9 aturan IF–THEN, mesin inferensi Mamdani, pemrosesan batch, grafik fungsi keanggotaan, arsitektur, diagram alir, dan contoh perhitungan M01 |
| 9. Model Evaluation / Results | Validasi karakteristik sistem (partisi kesatuan, kelengkapan aturan, ekuivalensi kategori, uji titik sudut, peta respons & monotonisitas, stabilitas diskretisasi), hasil 50 mahasiswa, kasus batas, visualisasi hasil klasifikasi, ekspor CSV & Excel 3 sheet |
| 10. Conclusion | Ringkasan rancangan, validasi & hasil, keterbatasan, dan reproduksibilitas |

## Ringkasan Konversi (Berkas yang Diubah vs Tidak Diubah)

**Dikonversi ke dalam notebook (logika asli dipertahankan):**

- `src/beasiswa_ukt_fuzzy.py` → Bagian 8 notebook: `trimf`, `trapmf`, `HimpunanFuzzy`, `VariabelFuzzy`, definisi `IPK`, `PENGHASILAN`, `SKOR`, `RULES`, `kategori_dari_skor`, `HasilInferensi`, `hitung_kelayakan`, `skor_banyak_titik`, `proses_dataframe`, serta `Z = np.linspace(0, 100, 1001)` dan batas crisp 37,5/62,5.
- `src/buat_gambar.py` → fungsi `buat_distribusi` (Bagian 7), `buat_mf`, `buat_arsitektur`, `buat_diagram_alir`, `buat_contoh` (Bagian 8), `buat_peta_respons`, `buat_hasil_klasifikasi` (Bagian 9), beserta gaya global `plt.rcParams`, palet warna, `fmt_id`, `fmt_tick`, dan nama berkas gambar yang sama.
- `src/buat_excel.py` → Bagian 9.5 notebook: ekspor `hasil_beasiswa_ukt.csv` dan `hasil_beasiswa_ukt.xlsx` dengan tiga sheet (`Hasil`, `Peringkat`, `Ringkasan`) serta format dan diagram batang yang sama.
- Logika validasi dari `src/laporan_bagian_c.py` → Bagian 9.1 notebook: pemeriksaan partisi kesatuan, kelengkapan aturan, ekuivalensi kategori, uji titik sudut, uji peta respons 161 × 161, dan uji diskretisasi Δz = 0,01 vs 0,1.
- Bagian EDA, data understanding, dan visualisasi sebaran ditambahkan sebagai sel notebook yang memakai dataset asli.

**Tidak diubah (tetap seperti berkas asli):**

- `data/beasiswa_ukt.xlsx` — dataset 50 mahasiswa.
- `gambar/` — 9 berkas PNG; hasil eksekusi notebook identik byte-per-byte dengan berkas asli.
- `hasil_beasiswa_ukt.csv` — identik dengan berkas asli; `hasil_beasiswa_ukt.xlsx` — nilai ketiga sheet dan diagram batang sama dengan berkas asli.
- `laporan_desain_fuzzy_beasiswa_ukt.docx` dan `.pdf` — laporan asli tidak diubah.
- Seluruh berkas `.py` asli tetap disimpan di `src/` sebagai cadangan dan masih dapat dijalankan. Penyesuaian hanya pada penentuan folder proyek (`BASE = Path(__file__).resolve().parent.parent`, karena skrip kini berada satu tingkat di dalam `src/`) pada `buat_excel.py`, `buat_gambar.py`, dan `buat_laporan.py`; logika perhitungan tidak diubah.

## Cara Menjalankan Notebook

Prasyarat: Python 3 (diuji pada Python 3.14). Pasang pustaka yang tercantum pada `requirements.txt`:

```powershell
pip install -r requirements.txt
```

1. Buka `notebooks/main_project.ipynb` di VS Code (ekstensi Jupyter) atau JupyterLab/Notebook.
2. Pilih kernel **Python 3**.
3. Jalankan semua sel dari atas ke bawah (`Run All`).

Alternatif dari terminal (menjalankan seluruh notebook dan menyimpan outputnya):

```powershell
jupyter nbconvert --to notebook --execute --inplace notebooks/main_project.ipynb
```

Catatan:

- Notebook mendeteksi folder proyek secara otomatis dari posisi kerja, sehingga dapat dijalankan dari folder proyek maupun dari folder `notebooks/`.
- Notebook membaca `data/beasiswa_ukt.xlsx` dan menulis ulang `gambar/*.png`, `hasil_beasiswa_ukt.csv`, serta `hasil_beasiswa_ukt.xlsx` menggunakan path relatif.
- Notebook tidak membuat atau mengubah laporan DOCX/PDF.

## Menjalankan Skrip Asli (Cadangan di `src/`)

Skrip lama tetap berfungsi dan dijalankan dari folder proyek:

```powershell
# 1. Inferensi satu mahasiswa
python src/beasiswa_ukt_fuzzy.py --ipk 3.64 --penghasilan 4.9

# 2. Pemrosesan massal data Excel ke CSV
python src/beasiswa_ukt_fuzzy.py --input data/beasiswa_ukt.xlsx --output hasil_beasiswa_ukt.csv

# 3. Membuat ulang Excel dan CSV hasil
python src/buat_excel.py

# 4. Membuat ulang seluruh gambar (folder gambar/)
python src/buat_gambar.py

# 5. Menyusun ulang laporan DOCX
python src/buat_laporan.py
```

Ekspor PDF dari DOCX menggunakan Microsoft Word melalui PowerShell (sesuaikan `$base` dengan folder proyek):

```powershell
$base = "C:\Users\zyog1\Documents\Code\fuzzy-beasiswa-ukt - Copy"
$word = New-Object -ComObject Word.Application
$word.Visible = $false
$doc = $word.Documents.Open("$base\laporan_desain_fuzzy_beasiswa_ukt.docx", $false, $true)
$doc.SaveAs2("$base\laporan_desain_fuzzy_beasiswa_ukt.pdf", 17)  # 17 = format PDF
$doc.Close($false)
$word.Quit()
```

Jika Word pernah tertutup tidak normal, tutup proses `WINWORD` yang tersisa sebelum menjalankan ekspor ulang (`Get-Process WINWORD -ErrorAction SilentlyContinue | Stop-Process -Force`), lalu jalankan `python -X utf8 src/buat_laporan.py` dan ekspor kembali.

## Ringkasan Desain

**Variabel dan kategori fuzzy**

| Variabel | Semesta | Kategori | Fungsi keanggotaan |
|---|---|---|---|
| IPK | [2,50; 4,00] | Rendah, Sedang, Tinggi | Trapesium (2,50; 2,50; 2,75; 3,25); Segitiga (2,75; 3,25; 3,75); Trapesium (3,25; 3,75; 4,00; 4,00) |
| Penghasilan orang tua (juta Rp/bulan) | [1,00; 17,00] | Rendah, Sedang, Tinggi | Trapesium (1,00; 1,00; 2,50; 6,00); Segitiga (2,50; 6,00; 10,00); Trapesium (6,00; 10,00; 17,00; 17,00) |
| Skor kelayakan | [0; 100] | Tidak Layak, Dipertimbangkan, Layak | Trapesium (0; 0; 25; 50); Segitiga (25; 50; 75); Trapesium (50; 75; 100; 100) |

**Basis aturan (9 aturan lengkap)**

| Kode | Aturan IF–THEN | Konsekuen |
|---|---|---|
| R1 | JIKA IPK Rendah DAN Penghasilan Rendah | Dipertimbangkan |
| R2 | JIKA IPK Rendah DAN Penghasilan Sedang | Tidak Layak |
| R3 | JIKA IPK Rendah DAN Penghasilan Tinggi | Tidak Layak |
| R4 | JIKA IPK Sedang DAN Penghasilan Rendah | Layak |
| R5 | JIKA IPK Sedang DAN Penghasilan Sedang | Dipertimbangkan |
| R6 | JIKA IPK Sedang DAN Penghasilan Tinggi | Tidak Layak |
| R7 | JIKA IPK Tinggi DAN Penghasilan Rendah | Layak |
| R8 | JIKA IPK Tinggi DAN Penghasilan Sedang | Layak |
| R9 | JIKA IPK Tinggi DAN Penghasilan Tinggi | Dipertimbangkan |

**Metode**: fuzzifikasi → aktivasi aturan AND = min → implikasi Mamdani = min → agregasi = max → defuzzifikasi centroid pada 1001 titik (Δz = 0,1). Kategori crisp ditentukan dari derajat keanggotaan keluaran tertinggi pada `z*`, ekuivalen dengan ambang **< 37,5** (Tidak Layak), **37,5–< 62,5** (Dipertimbangkan), dan **≥ 62,5** (Layak).

## Hasil Utama (50 Mahasiswa)

| Kategori | Jumlah | Persentase | Skor minimum | Skor rata-rata | Skor maksimum |
|---|---|---|---|---|---|
| Tidak Layak | 18 | 36% | 19,42 | 21,26 | 27,02 |
| Dipertimbangkan | 11 | 22% | 42,28 | 49,88 | 58,30 |
| Layak | 21 | 42% | 62,73 | 74,03 | 80,58 |

- Skor tertinggi 80,5815 dicapai oleh M24, M41, M42, M46, dan M49 (IPK 3,82–3,94; penghasilan 1,40–2,40).
- Skor terendah 19,4185 dicapai oleh M21 (IPK 2,68; penghasilan 13,40).
- Skor kelayakan adalah **indeks 0–100**, bukan persentase peluang. Skor maksimum yang dapat dihasilkan sistem adalah 80,58 (centroid himpunan Layak) dan minimum 19,42 (centroid himpunan Tidak Layak).
- Kategori **Dipertimbangkan** memerlukan verifikasi dokumen pendukung dan merupakan rekomendasi pendukung keputusan, bukan keputusan akhir.
- Basis aturan monoton pada tingkat aturan; permukaan respons memiliki variasi lokal non-monotonisitas di bawah 0,5 poin pada grid uji 161 × 161 (tidak mengubah kategori pada data yang diuji).
- Uji diskretisasi (Δz = 0,01 vs 0,1) menghasilkan selisih maksimum 0,0251 poin.

## Catatan

- Berkas asli data di folder Downloads tidak diubah; seluruh skrip dan notebook memakai salinan di `data/beasiswa_ukt.xlsx`.
- Angka pada laporan, notebook, dan berkas Excel/CSV dihitung dari mesin fuzzy yang sama, sehingga konsisten dan dapat direproduksi.
- Titik transisi fungsi keanggotaan ditetapkan dari sebaran data dan pertimbangan perancang; dapat dikalibrasi ulang apabila kebijakan beasiswa atau data sosial-ekonomi berubah.
