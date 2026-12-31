# pemrograman2-25183207046-Studi-Kasus1

- **Nama:** Yovika Anggun Dharmahita Djatmiko
- **NIM:** 25183207046
- **Kelas:** PTI 3A

# cara menjalankan program
- membuka software NetBeans
- membuat class abstract kendaraan (dengan atribut private: platNomor, merk, tarifPerHari. Memiliki constructor, getter, method konkret tampilkanInfo(), dan abstract method double hitungBiayaSewa(int hari). )
- membuat class turunan kendaraan, yaitu mobil dan motor. Class mobil memiliki atribut tambahan: boolean pakaiSopir. Biaya = tarif × hari, ditambah Rp150.000 per hari jika memakai sopir. Sedangkan class motor: Biaya = tarif × hari. Diskon 10% jika lama sewa minimal 3 hari.
- membuat main class untuk membuat objek dan menampilkan info, biaya tiap kendaraan, dan total biaya dengan perulangan.

# output
<img width="368" height="237" alt="image" src="https://github.com/user-attachments/assets/a0ed0983-57b2-4064-8a6f-da2f14621547" />

# menjawab pertanyaan
1. Mengapa class Kendaraan dibuat abstract? Apa yang terjadi jika Anda menulis new Kendaraan(...)?
- Kendaraan dibuat abstract karena berfungsi sebagai kerangka/blueprint umum untuk semua jenis kendaraan, bukan objek nyata yang berdiri sendiri. Aturan perhitungan biaya sewanya juga berbeda tiap jenis (Mobil dan Motor), sehingga diserahkan ke subclass lewat hitungBiayaSewa(int hari). Jika menulis new Kendaraan(...), akan terjadi compile error karena class abstract tidak dapat diinstansiasi secara langsung.

2. Apa keuntungan menyimpan Mobil dan Motor dalam satu list bertipe Kendaraan?
- Memungkinkan penerapan polymorphism: seluruh objek bisa diolah dalam satu perulangan yang seragam, memanggil tampilkanInfo() dan hitungBiayaSewa(hari) tanpa if-else pengecekan tipe manual, serta memudahkan penambahan jenis kendaraan baru di masa depan.
