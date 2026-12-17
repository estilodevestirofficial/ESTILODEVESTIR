# Estilo De Vestir — Katalog Sewa Dress

Website katalog sewa dress @estilodevestir__ (Jakarta Pusat).

## Isi
- `index.html` — halaman website
- `products.json` — data produk (nama, kode, warna, model, panjang, occasion, ukuran, harga, foto)
- `img/` — foto produk
- `logo.png`, `opening.mp4`, `opening.jpg` — logo dan video pembuka

## Menjalankan dengan GitHub Pages
Settings → Pages → Source: *Deploy from a branch* → Branch: `main` / root → Save.
Website akan tampil di `https://<username>.github.io/<nama-repo>/`.

## Mengubah produk
Edit `products.json`. Contoh satu produk:
```json
{"id":1,"n":"Dove Dress","code":null,"c":"Putih","m":"Strapless","l":"Maxi","o":"Formal","p":"Rp200.000 / 3 hari","s":["Size S","Bust 82 cm"],"sz":["S"],"b":null,"img":["p001.jpg"]}
```
`p` kosong (`null`) = tampil "Harga: tanya admin".

Nomor WhatsApp ada di `index.html` (cari `6287780267610`).
