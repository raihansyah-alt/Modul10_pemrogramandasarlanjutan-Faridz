# Modul 10 ? Magic Methods pada Python

Project ini berisi contoh dan latihan pemrograman Python tentang **magic methods** (juga disebut *dunder methods*). Materi ini menunjukkan cara mengatur perilaku objek saat digunakan dengan operasi dan fungsi bawaan Python, seperti `+`, `==`, `len()`, `str()`, dan `repr()`.

Materi ditujukan untuk pemula yang sudah mengenal dasar class dan objek Python.

## Tujuan pembelajaran

Setelah mempelajari contoh-contoh di project ini, diharapkan Anda memahami cara:

- membuat class dan objek;
- menyimpan data objek melalui atribut dan `__init__`;
- menentukan tampilan objek dengan `__str__` dan `__repr__`;
- menentukan perbandingan objek dengan `__eq__`;
- mengatur operasi `+` dan `*` dengan `__add__` dan `__mul__`;
- membuat `len(objek)` bekerja melalui `__len__`.

## Apa itu magic methods?

Magic methods adalah metode khusus yang namanya diawali dan diakhiri dua garis bawah, misalnya `__init__` dan `__add__`. Python memanggilnya secara otomatis ketika sintaks atau fungsi tertentu digunakan.

Contohnya, ekspresi:

```python
hasil = titik1 + titik2
```

akan memanggil metode `__add__` pada objek di sebelah kiri (`titik1`). Magic methods membuat objek buatan sendiri dapat digunakan dengan cara yang terasa alami di Python.

## Daftar file

| File | Materi |
|---|---|
| `MagicMethod_init.py` | Membuat objek `Person` dan menginisialisasi atribut melalui `__init__`. |
| `MagicMethod_str.py` | Membuat tampilan objek `Person` yang mudah dibaca dengan `__str__`. |
| `MagicMethod_repr.py` | Membuat representasi objek `Person` yang informatif dengan `__repr__`. |
| `MagicMethod_eq.py` | Membandingkan objek `Person` berdasarkan nama dan umur dengan `__eq__`. |
| `MagicMethod_add.py` | Menjumlahkan koordinat dua objek `Point` dengan `__add__`. |
| `MagicMethod_len.py` | Mengembalikan jumlah halaman buku melalui `__len__`. |
| `Implementasi_MagicMethods.py` | Contoh class `Vector` yang memakai beberapa magic methods sekaligus. |
| `Latihan_MagicMethod.py` | Latihan class `Rectangle` dengan tampilan, perbandingan, penjumlahan, dan perkalian. |
| `StudiKasus_ImplementasiMagicMethods.py` | Studi kasus class `Vector`; isinya saat ini sama dengan `Implementasi_MagicMethods.py`. |
| `Tugas_MagicMethod.py` | Tugas class `Time`, termasuk format, perbandingan, dan penjumlahan waktu. |

## Ringkasan magic methods

| Metode | Digunakan oleh | Fungsi pada contoh |
|---|---|---|
| `__init__(self, ...)` | Pembuatan objek, misalnya `Person("Adi", 35)` | Menyiapkan atribut awal objek. |
| `__str__(self)` | `str(objek)` atau `print(objek)` | Menghasilkan teks yang ramah dibaca. |
| `__repr__(self)` | `repr(objek)` | Menghasilkan representasi objek yang lebih informatif. |
| `__eq__(self, other)` | `objek1 == objek2` | Menentukan aturan untuk membandingkan dua objek. |
| `__add__(self, other)` | `objek1 + objek2` | Menentukan aturan penjumlahan objek. |
| `__mul__(self, scalar)` | `objek * angka` | Menentukan aturan perkalian objek dengan angka. |
| `__len__(self)` | `len(objek)` | Menghasilkan ukuran atau panjang objek sebagai bilangan bulat non-negatif. |

`self` merujuk ke objek yang sedang menjalankan metode. Dalam metode seperti `__add__` dan `__eq__`, `other` biasanya merujuk ke objek kedua yang diberikan di sisi kanan operator.

## Menjalankan contoh

Pastikan Python 3 sudah terpasang. Buka terminal di folder project, lalu jalankan file yang ingin dipelajari, misalnya:

```bash
python MagicMethod_add.py
```

Di beberapa instalasi Windows, perintah berikut mungkin digunakan:

```powershell
py MagicMethod_add.py
```

Setiap file merupakan contoh mandiri dan dapat dijalankan satu per satu. Amati kode, jalankan, lalu cocokkan hasil terminal dengan komentar output di dalam file.

## Catatan untuk memahami contoh

- Pada `Vector`, `__len__` menghitung panjang menggunakan rumus `sqrt(x**2 + y**2)`, kemudian mengubah hasilnya menjadi `int`. Konversi ini membuang bagian desimal; misalnya panjang vektor `(1, 1)` menjadi `1`.
- Pada `Rectangle`, penjumlahan menggabungkan nilai panjang dan lebar sesuai aturan yang dibuat di latihan. Ini adalah pilihan perilaku untuk contoh, bukan satu-satunya cara memaknai penjumlahan persegi panjang.
- Pada `Time`, penjumlahan membawa kelebihan detik menjadi menit dan kelebihan menit menjadi jam. Jam memakai modulo 24, sehingga waktu yang melewati tengah malam kembali ke jam 0 dan jumlah hari tidak disimpan.
- Beberapa metode mengasumsikan argumen yang diberikan adalah objek dengan atribut yang tepat. Memberikan tipe objek yang berbeda dapat menyebabkan error.

## Saran urutan belajar

1. Pelajari `MagicMethod_init.py` untuk memahami class, objek, atribut, dan `self`.
2. Bandingkan `MagicMethod_str.py` dengan `MagicMethod_repr.py`.
3. Pelajari `MagicMethod_eq.py`, lalu `MagicMethod_add.py`.
4. Coba `MagicMethod_len.py`.
5. Terakhir, ikuti alur beberapa metode sekaligus pada contoh `Vector`, latihan `Rectangle`, dan tugas `Time`.

## Lisensi dan atribusi

Materi ini merupakan kumpulan contoh praktikum pembelajaran. Tambahkan informasi dosen, mata kuliah, atau lisensi sesuai ketentuan kelas sebelum membagikan project secara publik.
