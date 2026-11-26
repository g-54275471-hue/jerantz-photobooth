# JERANTZ Photobooth — panduan pemasangan

## 1. Sambungkan Google Drive
1. Buka https://script.google.com/ dengan akaun yang mempunyai hak menambah fail ke folder Drive yang diberikan.
2. Klik New project. Padam kod asal dalam Code.gs. Buka fail Code.gs daripada pakej ini dengan Notepad, salin semua kod dan tampal ke editor Google.
3. Klik Save. Klik Deploy > New deployment. Pilih Web app.
4. Execute as: Me. Who has access: Anyone. Klik Deploy dan benarkan akses. Jika pilihan Anyone tidak tersedia, hubungi pentadbir akaun sekolah.
5. Salin Web app URL yang berakhir dengan /exec. Buka config.js dengan Notepad. Tampal URL di antara dua tanda petik kosong. Simpan fail.
6. Folder ID telah dimasukkan dalam Code.gs. Pastikan folder itu tidak dikongsi kepada orang ramai. Endpoint awam boleh disalahgunakan untuk menghantar fail; had saiz dan semakan penanda JPEG bukan pengesahan kandungan penuh. Nyahaktifkan deployment selepas majlis.

## 2. Terbitkan laman percuma
1. Ekstrak ZIP. Buka https://github.com/ dan daftar atau log masuk.
2. Klik New repository. Nama: jerantz-photobooth. Pilih Public, kemudian Create repository.
3. Klik uploading an existing file. Seret semua kandungan folder aplikasi termasuk folder frames (bukan ZIP) ke GitHub. Klik Commit changes.
4. Klik Settings > Pages. Source: Deploy from a branch. Branch: main, folder /(root). Klik Save.
5. Tunggu sehingga pautan Pages muncul. Buka pautan HTTPS tersebut. Kongsi pautan itu dengan tetamu. Jangan masukkan kata laluan atau rahsia dalam repositori awam.

## 3. Uji sebelum majlis
- Buka pautan, pilih warna dan bingkai, benarkan kamera. Ambil gambar dan semak folder Drive. Pastikan status benar-benar menyatakan gambar telah disimpan. Jika tidak, semak URL /exec, kebenaran Anyone, kuota dan sambungan rentas domain (CORS). Integrasi sebenar belum disahkan.
- Uji kamera depan/belakang, galeri, zum kiri/kanan, kiraan detik, muat turun, dan ketiga-tiga warna dalam kedua-dua orientasi.
- Tunggu lawatan pertama selesai memuat semua aset. Matikan internet, buka semula aplikasi, ambil gambar, hidupkan internet. Biarkan aplikasi terbuka sehingga status simpan selesai. Baris gilir disimpan dalam IndexedDB; jangan padam data pelayar. Penghantaran semasa aplikasi ditutup tidak dijamin.
- iPhone: buka Safari, tekan Kongsi > Tambah ke Skrin Utama. Untuk gambar, tekan Simpan ke Foto > Simpan Imej jika tersedia. Jika tidak, gunakan Fail > Kongsi > Simpan Imej.
- Android/Windows: buka Chrome atau Edge. Tekan Pasang aplikasi jika muncul, atau gunakan menu pelayar untuk pemasangan.
- Kamera meminta 4:3 sebagai pilihan ideal; perkakasan mungkin memberikan nisbah lain. Bingkai menggunakan bentuk asal melengkung dan potongan mengikut siluet hiasan, bukan segi empat lurus sepenuhnya.
- Dapatkan persetujuan sekolah/penjaga yang sesuai untuk gambar murid dan tetapkan tempoh simpanan. Simpan salinan secara manual jika perlu.

## Status ujian
Semakan sintaks JavaScript berjaya. Ujian Chromium dengan kamera palsu telah dicuba tetapi pelayar persekitaran menyekat semua URL localhost (ERR_BLOCKED_BY_ADMINISTRATOR). Oleh itu tiada tangkapan skrin ujian pelayar sebenar, dan kamera, pemasangan PWA, simpanan iPhone dan penghantaran Drive masih perlu diuji pada peranti sebenar. Sampel JPEG ialah komposit simulasi, bukan hasil kamera sebenar.
