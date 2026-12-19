# Render Blender di Google Colab

Render animasi Blender dengan GPU Google Colab, langsung dari browser. Cocok untuk laptop yang tidak sanggup merender sendiri.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Stevano016/render-blender-in-colab/blob/main/render_blender_colab.ipynb)

Notebook ini hanya punya satu sel kode. Isi beberapa pengaturan di bagian atas, jalankan, dan frame PNG beserta video MP4 tersimpan di Google Drive.

## Kenapa dibuat

Scene tugas saya (perumahan 3D, sekitar 19,2 juta poligon) membuat laptop crash setiap kali dirender. Targetnya 500 frame Full HD dengan Cycles, jadi rendernya dipindah ke Colab. Masalah berikutnya: sesi Colab bisa terputus kapan saja. Notebook ini dibuat supaya render yang terputus cukup dijalankan ulang.

## Fitur

- **Bisa dilanjutkan.** Sebelum merender, script mengecek frame mana yang sudah utuh di Drive. Hanya frame yang belum ada yang dirender.
- **Hasil langsung ke Google Drive.** Tiap frame yang selesai disalin ke Drive saat itu juga, jadi tidak hilang kalau sesi mati.
- **Progres per frame.** Tampil frame ke berapa, detik per frame, dan perkiraan sisa waktu.
- **OptiX, lalu CUDA.** Kalau OptiX tidak bisa dipakai, script otomatis mencoba CUDA.
- **Video otomatis.** Setelah semua frame lengkap, frame digabung jadi MP4 dengan ffmpeg.
- **Batas waktu opsional.** Script bisa berhenti rapi setelah sekian jam.

## Cara pakai

1. **Pack tekstur** di Blender: `File > External Data > Pack Resources`, lalu simpan. Tanpa ini tekstur jadi pink di komputer lain.
2. **Upload** file `.blend` ke sebuah folder di Google Drive.
3. **Buka notebook** lewat tombol *Open in Colab* di atas.
4. **Pilih GPU**: `Runtime > Change runtime type > T4 GPU`.
5. **Isi Bagian 1** di sel kode (lihat tabel di bawah), lalu jalankan selnya.

Saat pertama dijalankan, Colab meminta izin akses Google Drive.

## Pengaturan (Bagian 1)

| Pengaturan | Isi | Keterangan |
|---|---|---|
| `NAMA_FILE` | wajib | Nama file `.blend`, persis termasuk huruf besar-kecil |
| `FOLDER_DRIVE` | wajib | Folder di Google Drive tempat file berada |
| `VERSI_BLENDER` | wajib | Sama dengan Blender di laptop, atau lebih baru. Contoh `"4.2.3"`, `"5.2.2"` |
| `FOLDER_HASIL` | opsional | Nama subfolder untuk frame PNG |
| `FRAME_AWAL`, `FRAME_AKHIR` | opsional | Rentang frame |
| `LEBAR`, `TINGGI` | opsional | Resolusi |
| `SAMPLES` | opsional | Makin besar makin halus, tapi makin lama |
| `DENOISE` | opsional | `True` untuk menghilangkan bintik |
| `MESIN` | opsional | `"CYCLES"` disarankan. EEVEE sering gagal di Colab karena tidak ada layar |
| `FPS_VIDEO`, `BUAT_VIDEO` | opsional | Pengaturan video akhir |
| `BATAS_JAM` | opsional | `0` berarti tanpa batas |
| `CATAT_WAKTU` | opsional | `True` untuk mencatat waktu tiap frame dan tiap sesi ke CSV |
| `LABEL_UJI` | opsional | Penanda jalan uji di kolom `label_uji` CSV. `None` = pakai nama `FOLDER_HASIL` |
| `PAKSA_DEVICE` | opsional | `None` = OptiX, pindah ke CUDA kalau gagal. `"OPTIX"` atau `"CUDA"` = hanya device itu. `"CPU"` = render dengan CPU, boleh di runtime tanpa GPU |
| `MODE_UJI` | penelitian | `None` = normal (frame dianggap jadi hanya kalau PNG-nya utuh). `"tanpa_cek_utuh"` = cukup file-nya ada. `"blender_overwrite"` = Blender menulis langsung ke Drive dengan Overwrite dimatikan. Dua yang terakhir hanya untuk pembanding |
| `PUTUS_DETIK` | penelitian | Matikan sesi paksa (Blender dan kernel) setelah N detik, untuk menguji pemulihan. `None` = tidak |

Nilai `None` berarti "ikut pengaturan di file `.blend`".

## Hasil di Google Drive

```
Folder kamu/
  projek_saya.blend               <- kamu upload
  projek_saya_hasil_render.mp4    <- dibuat script (nama file + nama folder hasil)
  hasil_render/                   <- dibuat script
    frame_0001.png
    frame_0002.png
    ...
    log_frame.csv        <- catatan waktu tiap frame (kalau CATAT_WAKTU = True)
    log_sesi.csv         <- catatan tiap sesi Colab
```

## Catatan waktu (CSV)

Kalau `CATAT_WAKTU = True`, script mencatat data render ke dua file CSV di folder hasil. Tiap sesi menambah baris dan catatan lama tidak dihapus, jadi data dari beberapa sesi (misalnya akun gratis dan Pro) terkumpul di satu file. Kolom `label_uji` berisi `LABEL_UJI` (atau nama folder hasil), dan kolom `sesi` membedakan tiap kali sel dijalankan. Kalau folder hasil berisi CSV dari notebook versi lama dengan kolom berbeda, file lama itu diganti nama menjadi `log_..._lama_<sesi>.csv` dan dibuat file baru. Waktu ditulis dalam UTC.

`log_frame.csv`, satu baris per frame:

| Kolom | Isi |
|---|---|
| `gpu`, `device`, `versi_blender` | GPU Colab (mis. Tesla T4) atau model CPU, `OPTIX`, `CUDA`, atau `CPU`, versi Blender |
| `mesin`, `lebar`, `tinggi`, `samples` | Pengaturan yang benar-benar dipakai saat render (sudah termasuk persentase resolusi) |
| `dtk_render_blender` | Waktu render frame menurut Blender sendiri (baris `Time:`) |
| `dtk_simpan_blender` | Waktu Blender menyimpan PNG |
| `dtk_dinding` | Waktu nyata sejak frame sebelumnya. Untuk frame pertama tiap rentang, angka ini juga mencakup waktu Blender membuka file dan menyiapkan scene |
| `dtk_salin_drive` | Waktu menyalin PNG ke Google Drive |
| `memori_puncak_mb` | Memori tertinggi selama frame itu dirender, dari angka `Mem:` yang dilaporkan Cycles, dalam MB |

`log_sesi.csv` berisi baris `mulai` dan `akhir` untuk tiap sesi: frame yang sudah ada saat mulai, frame yang dirender, sebab berhenti (`selesai`, `batas waktu`, `dihentikan`, `gagal`), waktu persiapan (mount Drive, unduh Blender, salin file), dan total waktu. Sesi yang punya baris `mulai` tetapi tidak punya baris `akhir` berarti diputus Colab di tengah jalan.

## Melanjutkan render yang terputus

Jalankan sel yang sama lagi, hari itu atau besoknya. Script menghitung frame yang belum ada dan meneruskan dari sana.

## Alat uji integritas (penelitian)

`alat_uji_integritas.ipynb` dipakai bersama notebook render untuk menguji keandalan saat sesi putus. Tidak perlu GPU.

| `AKSI` | Yang dilakukan | Dicatat ke |
|---|---|---|
| `"rusakkan"` | Memotong `JUMLAH_RUSAK` frame utuh (pilihan acak dengan `BENIH` tetap) jadi `SISA_PERSEN` persen ukurannya. Frame asli dicadangkan di `_cadangan_injeksi/` | `injeksi.csv` |
| `"cek"` | Memeriksa setiap frame: ada, tanda PNG dan `IEND`, bisa dibuka utuh, SHA-256 | `cek_integritas.csv` |
| `"pulihkan"` | Mengembalikan frame asli dari cadangan | — |

## Angka dari proyek saya

Scene perumahan, 500 frame, 1920×1080, 320 sample, 30 fps:

| GPU | Waktu per frame |
|---|---|
| T4 (Colab gratis) | sekitar 100 detik |
| L4 (Colab Pro) | sekitar 32 detik |

Angka ini hanya gambaran. Waktu render sangat bergantung pada scene, resolusi, dan jumlah sample.

## Kendala umum

| Kendala | Solusi |
|---|---|
| Tekstur pink | Pack tekstur ke file `.blend` sebelum upload |
| Sesi Colab terputus | Jalankan ulang sel yang sama |
| "No backend with GPU available" | GPU gratis sedang penuh. Coba lagi nanti; siang hari WIB biasanya lebih longgar |
| File `.blend` tidak terbuka | Samakan `VERSI_BLENDER` dengan Blender di laptop |
| File tidak ditemukan | Cek `NAMA_FILE` dan `FOLDER_DRIVE` |

## Tips

- Tes 1 sampai 5 frame dulu sebelum render penuh.
- Mulai dari samples kecil, lalu naikkan kalau hasilnya masih berbintik.
- Biarkan tab Colab terbuka selama render.

## Lisensi

[MIT](LICENSE). Bebas dipakai dan diubah.
