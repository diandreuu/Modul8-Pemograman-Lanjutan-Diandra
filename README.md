# Modul 8: Enkapsulasi dan Access Modifier

Folder ini berisi contoh-contoh Python untuk mempelajari **enkapsulasi**. Enkapsulasi adalah cara mengatur data di dalam sebuah class agar penggunaannya lebih terkontrol.

## Tujuan belajar

Setelah mempelajari contoh di folder ini, Anda diharapkan memahami:

- Perbedaan atribut public, protected, dan private.
- Cara membaca dan mengubah data melalui method.
- Cara menggunakan `@property` untuk memvalidasi data.
- Penerapan enkapsulasi pada rekening bank dan pewarisan class.

## Konsep dasar

Di Python, garis bawah pada nama atribut merupakan petunjuk tentang cara atribut sebaiknya digunakan:

| Contoh | Makna |
| --- | --- |
| `nama` | Public: biasanya boleh diakses langsung. |
| `_nilai` | Protected: sebaiknya digunakan dari dalam class atau class turunannya. |
| `__jurusan` | Private: dimaksudkan untuk digunakan dari dalam class. |

Python tidak benar-benar melarang akses ke atribut berawalan garis bawah. Satu garis bawah adalah konvensi. Dua garis bawah membuat Python mengubah nama atribut secara internal (*name mangling*), tetapi bukan fitur keamanan.

Enkapsulasi juga memungkinkan class memeriksa data sebelum menyimpannya. Contohnya, nilai mahasiswa dapat dibatasi antara 0 dan 100, sedangkan saldo rekening tidak boleh dibuat negatif.

## Daftar file

| File | Isi |
| --- | --- |
| `KonsepEnkapsulasi.py` | Contoh dasar atribut public dan protected serta method untuk menampilkan nilai. |
| `AccessModifiers.py` | Contoh atribut public, protected, dan private. |
| `SingleDoubleUnderscore.py` | Perbedaan satu dan dua garis bawah, termasuk contoh *name mangling*. |
| `PropertyDecorators.py` | Contoh `@property` dan setter untuk membatasi nilai mahasiswa dari 0 sampai 100. |
| `LatihanAccessModifiers.py` | Contoh rekening bank dengan operasi deposit dan penarikan saldo. Program ini meminta input dari pengguna. |
| `StudiKasusEnkapsulasi.py` | Contoh data telepon yang hanya menerima 12 digit angka. |
| `TugasAccessModifiers.py` | Contoh class `Student` dan `GraduateStudent`, termasuk pewarisan dan penggunaan `super()`. Program ini meminta input dari pengguna. |

## Cara menjalankan

Pastikan Python sudah terpasang. Buka terminal di folder ini, lalu jalankan file yang ingin dipelajari, misalnya:

```powershell
py AccessModifiers.py
```

Ganti `AccessModifiers.py` dengan nama file lain untuk menjalankan contoh yang berbeda. File `LatihanAccessModifiers.py` dan `TugasAccessModifiers.py` akan meminta Anda mengetik data atau memilih aksi di terminal.

Jika perintah `py` tidak tersedia, coba:

```powershell
python AccessModifiers.py
```

## Urutan belajar yang disarankan

1. Mulai dari `KonsepEnkapsulasi.py`.
2. Bandingkan atribut di `AccessModifiers.py` dan `SingleDoubleUnderscore.py`.
3. Pelajari getter dan setter melalui `PropertyDecorators.py`.
4. Lihat penerapan enkapsulasi pada `StudiKasusEnkapsulasi.py` dan `LatihanAccessModifiers.py`.
5. Pelajari pewarisan pada `TugasAccessModifiers.py`.

## Istilah penting

- **Class**: cetak biru untuk membuat objek.
- **Objek**: hasil yang dibuat dari sebuah class.
- **Atribut**: data yang dimiliki objek, misalnya nama atau nilai.
- **Method**: fungsi yang dimiliki class.
- **Getter**: cara membaca nilai melalui property.
- **Setter**: cara mengubah nilai melalui property, biasanya disertai validasi.
- **Pewarisan**: cara membuat class baru berdasarkan class yang sudah ada.
- **`ValueError`**: jenis kesalahan yang digunakan contoh ketika input tidak memenuhi aturan.
