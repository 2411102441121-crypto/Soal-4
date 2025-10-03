# Profil Instagram with Bootstrap 5

## Struktur File
- `index.html` --> file utama.
- `custom.css` --> CSS untuk mempercantik feed dan sorotan.
- `images` --> semua gambar (profil, story, feed).
- `README.md` --> Penjelasan.

## Build/Run
1. Buka ZIP file.
2. Buka link GitHub. 
3. Buka `index.html` langsung di browser.

## Dependensi
- Bootstrap 5
- HTML, CSS

## Desain Grid
- Mobile (≤576px): 1 kolom feed → supaya foto jelas.
- Tablet (≥768px): 2–3 kolom feed → efisien tapi masih terbaca.
- Desktop (≥992px): 4–6 kolom feed → memanfaatkan lebar layar.

## Pertanyaan dan Jawaban README

- Mengapa memilih konfigurasi col
tertentu untuk tiap breakpoint?
`- Mobile (≤576px): 1 kolom feed → supaya foto jelas.`
`- Tablet (≥768px): 2–3 kolom feed → efisien tapi masih terbaca.`
`- Desktop (≥992px): 4–6 kolom feed → memanfaatkan lebar layar.`

- Bagaimana kamu memastikan tombol
 Follow/ Edit Profile tetap mudah
 dijangkau di mobile? Jelaskan
 pendekatannya!
**Tombol Follow menggunakan (order-*) dan Edit Profile menggunakan (flex-md-row). Karena di mobile menggunakan "vertikal penuh (w-100) untuk mudah dijangkau ibu jari. Sedangkan di desktop menggunakan "horizontal" untuk merapikan.**

- Jika postingan bertambah jadi 50, apa
 potensi masalah dan bagaimana
 solusi gridmu mengatasinya?
`Jika postingan bertambah menjadi 50, maka grid akan otomatis membuat baris baru. Potensi masalahnya: ukuran gambar tidak konsisten. Solusi: bisa memakai "object-fit: cover + img-fluid".`