## Profile Instagram Tailwind

## Penjelasan Desain
**Projek ini adalah profil instagram sederhana dengan menggunakan Tailwind CSS (utility-first) dengan pendekatan mobile-first. Struktur halaman:**
`- Header`
`- Profile (foto profil, bio, statistik, tombol)`
`- Sorotan`
`- Feed (minimal 12 gambar)`
`- Footer`
**Semua layout responsif menggunakan utility Tailwind tanpa CSS custom**

## Pertanyaan dan Jawaban README

- Jelaskan keputusan grid-cols/gap di
tiap breakpoint — kenapa begitu?
--> `grid-cols-2 di mobile → gambar lebih besar.`
--> `md:grid-cols-3 di tablet → lebih padat.`
--> `lg:grid-cols-4 di desktop → optimalkan ruang.`
--> `gap-1 vs gap-2 → sesuaikan ukuran layar.`

- Bagaimana kamu memanfaatkan
utility responsive Tailwind untuk
memecahkan masalah layout yang
muncul di mobile?
**Order utilities (order-1 md:order-2) = membuat foto profil berada di atas (mobile), sedangkan desktop sejajar dengan bio.**
**Responsive spacing & text (text-sm md:text-base, px-2 md:px-4) = tombol Follow/Edit menyesuaikan ukuran sesuai layar.**
**Hidden/visible utilities (hidden md:inline-block) = tombol edit profil akan ada jika layar lebih besar.**

- Jelaskan trade-off antara memakai
banyak utility classes vs membuat
component CSS tersendiri!
`Utility Classes (Tailwind):`
## - Cepat dan langsung terlihat hasilnya.
## - Cocok untuk Prototyping, karena konsisten dan sedikit bug.
## - Membuat HTML panjang dan kurang bersih.

`Custom CSS Tersendiri`
## - Lebih rapi, readable, dan bisa dipakai ulang.
## - Cocok untuk proyek besar.
## - Membutuhkan setup tambahan, tidak secepat utility-first.