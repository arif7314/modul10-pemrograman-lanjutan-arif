# Modul 10: Magic Methods di Python

Folder ini berisi contoh dan latihan tentang **magic methods** pada Python. Materi ini membantu kita mengatur bagaimana objek buatan sendiri berperilaku saat digunakan dengan operasi Python, seperti `print()`, `len()`, `==`, dan `+`.

## Apa itu magic method?

Magic method adalah metode khusus yang namanya diawali dan diakhiri dua garis bawah, misalnya `__init__` atau `__add__`. Python akan memanggil metode tersebut pada saat tertentu.

Contohnya, ekspresi `titik1 + titik2` akan menggunakan metode `__add__()` yang dibuat di dalam class objek tersebut. Jadi, kita dapat menentukan sendiri arti operasi itu untuk objek kita.

## Materi dalam modul ini

| Magic method | Kegunaan | Contoh |
| --- | --- | --- |
| `__init__` | Menyiapkan data saat objek dibuat | `Person("Adi", 35)` |
| `__str__` | Menyediakan tampilan yang mudah dibaca | `print(objek)` |
| `__repr__` | Menyediakan representasi objek yang lebih jelas | `repr(objek)` |
| `__len__` | Menentukan hasil dari `len(objek)` | `len(buku)` |
| `__eq__` | Menentukan cara membandingkan objek dengan `==` | `orang1 == orang2` |
| `__add__` | Menentukan cara menjumlahkan objek dengan `+` | `titik1 + titik2` |
| `__mul__` | Menentukan cara mengalikan objek dengan `*` | `vektor * 3` |

`__str__` biasanya ditujukan untuk tampilan yang nyaman dibaca. `__repr__` biasanya menampilkan informasi yang lebih menjelaskan objek. Pada contoh-contoh ini, `__len__` juga dipakai untuk menghitung jumlah halaman buku atau panjang vektor, sesuai aturan yang dibuat oleh class masing-masing.

## Daftar file

- `MagicMethod_init.py` — membuat objek dan menyimpan data awal dengan `__init__`.
- `MagicMethod_str.py` — membuat tampilan objek yang mudah dibaca dengan `__str__`.
- `MagicMethod_repr.py` — menampilkan representasi objek dengan `__repr__`.
- `MagicMethod_len.py` — menentukan nilai yang dihasilkan `len()` dengan `__len__`.
- `MagicMethod_eq.py` — membandingkan data dua objek dengan `__eq__`.
- `MagicMethod_add.py` — menjumlahkan dua objek titik dengan `__add__`.
- `Implementasi_MagicMethods.py` — contoh gabungan menggunakan class `Vector`.
- `Latihan_MagicMethod.py` — contoh latihan tambahan menggunakan class `Vector`.
- `StudiKasus_ImplementasiMagicMethods.py` — studi kasus magic methods pada class `Rectangle`.
- `Tugas_MagicMethod.py` — contoh penerapan magic methods pada class `Time`.

## Cara menjalankan contoh

Pastikan Python sudah terpasang. Buka terminal di folder ini, lalu jalankan salah satu file, misalnya:

```bash
python MagicMethod_add.py
```

Di beberapa komputer Windows, perintah berikut dapat digunakan jika `python` tidak dikenali:

```bash
py MagicMethod_add.py
```

Ganti nama file pada perintah tersebut untuk mencoba contoh lainnya. Program-program ini merupakan contoh mandiri dan tidak memerlukan paket tambahan.

## Cara belajar yang disarankan

1. Mulai dari `MagicMethod_init.py` untuk memahami class, objek, dan data awal.
2. Coba `MagicMethod_str.py` dan `MagicMethod_repr.py` untuk melihat perbedaan tampilan objek.
3. Pelajari `MagicMethod_len.py`, `MagicMethod_eq.py`, dan `MagicMethod_add.py` satu per satu.
4. Lanjutkan ke `Implementasi_MagicMethods.py` dan `Latihan_MagicMethod.py`.
5. Terakhir, amati bagaimana beberapa metode digabungkan di studi kasus `Rectangle` dan tugas `Time`.

Jalankan file, ubah nilai masukan, lalu amati perubahan hasilnya. Dengan begitu, kita dapat melihat hubungan antara metode di dalam class dan operasi yang dilakukan pada objek.
