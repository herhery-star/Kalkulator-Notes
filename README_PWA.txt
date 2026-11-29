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
