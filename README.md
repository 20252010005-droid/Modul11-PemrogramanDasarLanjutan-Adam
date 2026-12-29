# Modul 11 - Destruktor pada Python

Kumpulan program praktikum untuk mempelajari siklus hidup objek dan penggunaan
destruktor (`__del__`) di Python. Contoh-contohnya memperlihatkan pembuatan
objek, cakupan variabel di dalam fungsi, serta pengelolaan file menggunakan
class.

## Tujuan pembelajaran

Setelah mempelajari program-program di folder ini, diharapkan Anda memahami:

- hubungan antara class, objek, atribut, dan method;
- fungsi `__init__` saat sebuah objek dibuat;
- fungsi `__del__` saat sebuah objek dibersihkan;
- perbedaan objek lokal di dalam fungsi dan objek yang dikembalikan dari fungsi;
- cara membuka, menulis, dan menutup file melalui objek pengelola file.

## Daftar program

| File | Materi |
| --- | --- |
| `KonsepDestruktor.py` | Membuat objek dan menghapus referensinya secara eksplisit dengan `del`. |
| `DestruktorSkalaLingkup.py` | Objek yang dibuat sebagai variabel lokal di dalam fungsi. |
| `DestruktorSkalaLingkup2.py` | Mengembalikan objek dari fungsi agar tetap dapat digunakan di luar fungsi. |
| `LatihanDestruktor.py` | Simulasi objek koneksi database yang menampilkan pesan saat dibuat dan dibersihkan. |
| `StudiKasus.py` | Menulis file melalui class `FileManager` dan menutup file saat objek dibersihkan. |
| `TugasDestruktor.py` | Contoh berbahasa Indonesia untuk menulis ke `output.txt` melalui class `PengelolaFile`. |
| `contoh.txt` | File keluaran dari `StudiKasus.py`. |
| `output.txt` | File keluaran dari `TugasDestruktor.py`. |

## Konsep penting

- **Class** adalah cetak biru untuk membuat objek. Contohnya `Contoh` dan
  `FileManager`.
- **Objek** adalah hasil yang dibuat dari class, misalnya `Contoh("Objek1")`.
- **Atribut** menyimpan data milik objek. `self.nama = nama` menyimpan nama
  pada objek yang sedang dibuat.
- **Method** adalah fungsi yang didefinisikan di dalam class.
- **`self`** merujuk ke objek yang sedang menjalankan method.
- **`__init__`** dijalankan ketika objek dibuat dan biasanya menyiapkan atribut
  atau sumber daya yang akan digunakan.
- **`__del__`** adalah method khusus yang dapat dipanggil Python ketika objek
  dibersihkan. Method ini sering disebut destruktor.
- **Cakupan (scope)** menentukan di bagian program mana sebuah nama variabel
  dapat digunakan. Variabel lokal di dalam fungsi tidak dapat langsung dipakai
  dari luar fungsi.

`del nama_objek` menghapus referensi dengan nama tersebut. Jika masih ada
referensi lain ke objek yang sama, objeknya belum tentu dibersihkan. Waktu
pemanggilan `__del__` juga tidak dijamin; karena itu, jangan mengandalkannya
untuk pekerjaan yang harus selesai tepat pada waktunya.

## Menjalankan program

Pastikan Python sudah terpasang, buka terminal di folder ini, lalu jalankan
program yang ingin dipelajari. Contoh di Windows:

```powershell
python .\KonsepDestruktor.py
python .\DestruktorSkalaLingkup.py
python .\DestruktorSkalaLingkup2.py
python .\LatihanDestruktor.py
python .\StudiKasus.py
python .\TugasDestruktor.py
```

Setiap file adalah contoh mandiri. Perhatikan pesan yang dicetak di terminal
dan, untuk dua contoh pengelolaan file, periksa perubahan pada `contoh.txt`
atau `output.txt`.

> **Perhatian:** `StudiKasus.py` dan `TugasDestruktor.py` membuka file dalam
> mode `"w"`. Menjalankannya kembali akan mengganti isi file keluaran yang
> bersangkutan.

## Praktik pengelolaan file yang disarankan

Modul ini memakai `__del__` untuk memperkenalkan konsep destruktor. Untuk
program sehari-hari, gunakan `with` saat bekerja dengan file. File akan ditutup
ketika blok selesai, termasuk jika terjadi error:

```python
with open("contoh.txt", "w", encoding="utf-8") as file:
    file.write("Teks contoh.\n")
```

## Catatan

`LatihanDestruktor.py` hanya mensimulasikan status koneksi dengan teks; program
tersebut tidak membuka koneksi database sungguhan. Contoh pengelolaan file
menggunakan `pathlib` agar nama file relatif diarahkan ke folder tempat script
berada.
