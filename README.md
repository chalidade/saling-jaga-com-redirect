# saling-jaga.com → covatom.com

Isi repo GitHub Pages kecil yang melayani saling-jaga.com setelah situs utama pindah ke covatom.com.

- Semua alamat dialihkan dengan path, query, dan bagian setelah `#` tetap utuh, jadi QR gabung lama
  (`saling-jaga.com/j#...`) dan link unduhan APK tetap jalan.
- `.well-known/assetlinks.json` tidak dialihkan, karena Android memeriksa link aplikasi di saling-jaga.com
  tanpa mengikuti pengalihan. Samakan isinya dengan `docs/.well-known/assetlinks.json` kalau yang itu berubah.

Pasang: buat repo publik baru (`saling-jaga-com-redirect`), unggah isi folder ini (termasuk `.nojekyll`
dan `.well-known/`), lalu Settings → Pages → Deploy from branch `main` / root, dan Custom domain `saling-jaga.com`.
