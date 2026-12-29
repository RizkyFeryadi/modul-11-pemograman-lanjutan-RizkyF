# Modul 11: Destruktor pada Python

Folder ini berisi contoh dan latihan tentang **destruktor** di Python. Materi utamanya adalah bagaimana objek dibuat, kapan objek bisa dibersihkan, dan bagaimana menutup sumber daya seperti file.

README ini ditujukan untuk pemula. Cobalah jalankan setiap contoh dan perhatikan pesan yang muncul di terminal.

## Persiapan

Pastikan Python sudah terpasang. Untuk memeriksa instalasi, buka terminal lalu jalankan:

```bash
python --version
```

Jika perintah `python` tidak dikenali di Windows, coba:

```powershell
py --version
```

Tidak ada paket tambahan yang perlu dipasang untuk menjalankan contoh-contoh dalam folder ini.

## Cara menjalankan contoh

Buka terminal di folder project ini, lalu jalankan salah satu berkas. Contohnya:

```bash
python KonsepDestruktor.py
```

Di Windows, perintah berikut juga bisa digunakan:

```powershell
py KonsepDestruktor.py
```

Ganti nama berkas sesuai contoh yang ingin dicoba. Jalankan satu per satu agar hasil setiap contoh lebih mudah dipahami.

## Isi folder

| Berkas | Yang dipelajari |
| --- | --- |
| `KonsepDestruktor.py` | Membuat objek dan menghapus referensinya menggunakan `del`. |
| `DestruktorSkalaLingkup.py` | Melihat objek lokal di dalam fungsi dan saat fungsi selesai. |
| `DestruktorSkalaLingkup2.py` | Mengembalikan objek dari fungsi agar masih bisa digunakan di luar fungsi. |
| `LatihanDestruktor.py` | Simulasi objek koneksi database yang menampilkan pesan saat dibuat dan dibersihkan. |
| `StudiKasus.py` | Membuka file, menulis data, lalu menutup file saat objek pengelola dibersihkan. |
| `TugasDestruktor.py` | Contoh lain pengelolaan file dengan nama kelas dan metode berbahasa Indonesia. |
| `contoh.txt` | File yang digunakan oleh `StudiKasus.py`. |
| `output.txt` | File yang digunakan oleh `TugasDestruktor.py`. |

## Konsep penting

### Objek dan metode khusus

Objek adalah sesuatu yang dibuat dari sebuah kelas. Misalnya, `Contoh("Objek1")` membuat objek dari kelas `Contoh`.

- `__init__` dijalankan ketika objek dibuat. Biasanya metode ini mengisi data awal, seperti nama objek atau membuka file.
- `__del__` dapat dijalankan ketika objek akan dibersihkan. Contoh dalam modul menggunakannya untuk menampilkan pesan atau menutup file.
- `self` adalah cara metode mengakses objek yang sedang digunakan. Contohnya, `self.nama` berarti data `nama` milik objek itu.

### Apa yang dilakukan `del`?

`del objek` menghapus nama/referensi `objek` dari program. Perintah ini **tidak selalu langsung menghancurkan objek**. Jika masih ada nama lain yang menunjuk ke objek yang sama, objek tersebut masih dapat digunakan.

Begitu juga ketika sebuah fungsi selesai: variabel lokalnya tidak lagi tersedia di luar fungsi, tetapi objeknya dapat tetap hidup jika fungsi mengembalikan objek itu atau ada referensi lain.

### Jangan bergantung pada waktu pemanggilan `__del__`

Python mengatur pembersihan objek, dan waktu tepat `__del__` dijalankan tidak selalu cocok dijadikan jaminan untuk pekerjaan penting. Untuk file, cara yang lebih aman dan umum adalah memakai `with`, karena file ditutup otomatis ketika blok selesai:

```python
with open("contoh.txt", "w", encoding="utf-8") as file:
    file.write("Ini adalah contoh data.\n")
```

Mode `"w"` berarti file dibuka untuk ditulis dan isi sebelumnya akan diganti. Jika ingin menambahkan isi di akhir file, gunakan mode `"a"` (*append*).

## Hasil yang diharapkan

Contoh-contoh akan mencetak pesan ketika objek dibuat dan ketika kode pembersihannya dijalankan. Contoh pengelolaan file juga menulis teks ke `contoh.txt` atau `output.txt`.

Isi file dapat berubah setiap kali contoh dijalankan karena kedua contoh membuka file dengan mode `"w"` dan menimpa isi lama.

## Urutan belajar yang disarankan

1. Jalankan `KonsepDestruktor.py` dan pahami `__init__`, `__del__`, serta `del`.
2. Bandingkan `DestruktorSkalaLingkup.py` dengan `DestruktorSkalaLingkup2.py`.
3. Jalankan `LatihanDestruktor.py` untuk melihat contoh simulasi koneksi.
4. Jalankan `StudiKasus.py` dan `TugasDestruktor.py`, lalu periksa isi file hasilnya.
5. Coba tulis kembali contoh pengelolaan file menggunakan `with`.

## Tujuan pembelajaran

Setelah mempelajari folder ini, diharapkan kamu dapat menjelaskan fungsi dasar `__init__` dan `__del__`, memahami bahwa objek dapat tetap hidup selama masih memiliki referensi, serta mengenali cara yang lebih aman untuk mengelola file.
