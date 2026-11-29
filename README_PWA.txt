# Kalkulator Notes PWA

Paket PWA untuk aplikasi Kalkulator Notes.

## Isi folder

- `index.html` — aplikasi Kalkulator Notes versi multi-perhitungan, edit, notes, share, penyimpanan sementara, format persen (%) dan desimal, serta tata letak layar ponsel yang menahan keypad di bagian bawah, membuat daftar perhitungan dapat digulir, dan mengelompokkan histori dengan tombol +Count.
- `manifest.webmanifest` — identitas dan pengaturan instalasi PWA.
- `sw.js` — service worker untuk cache aplikasi dan penggunaan offline setelah kunjungan pertama.
- `icons/` — ikon aplikasi orange, hitam, dan putih untuk Android, browser, serta iOS.

## Cara memasang di hosting

1. Unggah **seluruh isi folder ini** ke satu folder di hosting yang menggunakan HTTPS.
2. Pastikan `index.html`, `manifest.webmanifest`, `sw.js`, dan folder `icons` berada pada satu tingkat seperti struktur paket.
3. Buka alamat `index.html` melalui browser ponsel.
4. Android/Chrome: gunakan menu **Install app** atau **Tambahkan ke layar utama**.
5. iPhone/iPad: buka lewat Safari, pilih **Share**, lalu **Add to Home Screen**.

## Menguji offline

Buka aplikasi sekali saat online dan tunggu service worker terpasang. Setelah itu, coba aktifkan mode pesawat lalu buka kembali aplikasi dari ikon PWA. App shell akan tersedia dari cache; fitur penyimpanan catatan tetap memakai Local Storage browser/perangkat.

## Catatan penting

- PWA membutuhkan HTTPS (atau `localhost` untuk pengujian lokal). Membuka file HTML langsung (`file://`) tidak mengaktifkan service worker.
- Data catatan tersimpan secara lokal pada browser/perangkat yang sama, bukan tersinkron otomatis antarperangkat.
- Cache aplikasi telah dinaikkan ke `kalkulator-notes-shell-v4` agar versi tata letak terbaru diambil saat service worker diperbarui.

Pembaruan MultiCount:
- Tombol '=' menyelesaikan satu baris perhitungan dan menyimpan histori; perhitungan berikutnya berlanjut sebagai baris berikutnya dalam Count yang sama.
- Tombol '+Count' memulai kelompok perhitungan baru yang terpisah.
- Setiap ekspresi ditampilkan tetap satu baris; bila terlalu panjang, geser horizontal pada baris tersebut untuk melihat bagian lainnya.
- Teks yang dibagikan memisahkan kelompok Count dengan satu baris kosong.


Pembaruan Expression Flow:
- Saat mengetik, seluruh ekspresi dan semua operator tetap terlihat pada baris ekspresi; preview hasil dihitung dinamis.
- Tombol '=' menyimpan satu ekspresi lengkap sebagai satu baris histori, lalu display hanya menunjukkan hasil.
- Setelah '=', menekan operator meneruskan hasil sebelumnya sebagai angka pertama untuk hitungan berikutnya.
- Tombol '+Count' memulai kelompok perhitungan baru yang terpisah.
- Mendukung prioritas operasi standar (kali/bagi sebelum tambah/kurang), persen postfix (%) dan desimal dengan koma pada tampilan.
- Mengetuk baris histori memuat ekspresi utuh ke display untuk diedit; '=' memperbarui baris yang sama.
- Cache service worker dinaikkan ke kalkulator-notes-shell-v5.


Pembaruan perilaku display (v6):
- Selama mengetik, seluruh ekspresi dipertahankan pada baris display bagian atas. Ukuran teks mengecil otomatis agar muat bila memungkinkan; ekspresi yang sangat panjang tetap dapat digeser mendatar tanpa pindah baris.
- Setelah tombol = ditekan, ekspresi lengkap tetap terlihat di bagian atas dan hasil tampil besar di kanan bawah display.
- Hasil terakhir menjadi angka awal ketika operator berikutnya ditekan, sehingga pengguna dapat melanjutkan operasi tanpa kehilangan histori ekspresi sebelumnya.
- Tombol +Count memulai perhitungan baru dalam kelompok Count baru.


Pembaruan Clear All (v7):
- Tombol Clear pada panel fitur menghapus semua baris hasil perhitungan pada lembar aktif sekaligus input kalkulasi yang belum diselesaikan.
- Penghapusan meminta konfirmasi terlebih dahulu.
- Catatan teks (Notes) dan daftar catatan yang telah disimpan tidak ikut dihapus.
- Tombol × pada setiap baris tetap tersedia untuk menghapus satu perhitungan saja.
- Cache service worker dinaikkan ke kalkulator-notes-shell-v7.


Pembaruan versi v8: keypad kini menyediakan tombol kurung buka ( dan kurung tutup ). Ekspresi dengan tanda kurung dihitung memakai prioritas operasi matematika standar; kurung yang belum berpasangan atau ekspresi belum lengkap tidak disimpan sebagai hasil.
