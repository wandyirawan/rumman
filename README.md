# Rumman — ERP Tumbuh (رُمَّان)

> Status: **draft brainstorming v0**. Belum ada keputusan final.
> Versi sebelumnya ada di branch `archive/rumman-v0`.

## Ide besarnya

Rumman adalah payung project. Judul besarnya: **ERP Tumbuh**.

Istilah “tumbuh” dipinjam dari arsitektur. Rumah tumbuh dibangun
bertahap. Fondasi dan struktur inti disiapkan di awal. Ruang baru
ditambah belakangan sesuai kebutuhan penghuni. Penghuni tidak perlu
pindah rumah setiap kali butuh ruang tambahan.

ERP Tumbuh memakai logika yang sama:

- Mulai dari core terkecil yang sudah bisa dipakai betulan.
- Tambah kemampuan belakangan, tanpa membongkar core yang lama.
- Setiap tambahan harus bisa berdiri sendiri dan bisa dilepas lagi.
- Pengguna tidak dipaksa memakai semua kemampuan sejak hari pertama.

## Pertanyaan yang masih terbuka

Dokumen ini sengaja belum menjawab ini. Ini bahan brainstorming.

1. Tumbuh untuk siapa? Satu toko kecil, satu perusahaan multi-gudang,
   atau keduanya dengan jalur yang berbeda?
2. Unit tumbuh itu apa? Service baru, modul di dalam service,
   site atau cabang baru, atau ketiganya?
3. Core minimum di hari pertama itu apa? Sekadar login dan stok,
   atau sudah harus ada penjualan dan kas?
4. Rust tetap jadi fondasi untuk semua service baru, atau tiap
   service boleh memilih stack sendiri asal kontraknya sama?
5. Master produk tinggal di mana? Di granate selaku katalog,
   atau CMS dan katalog dipisah lagi?
6. Order atau OMS tinggal di mana? Di orange selaku sales order,
   atau dipisah dari invoice dan pembayaran?
7. Apa yang sengaja tidak akan dibangun oleh Rumman?

## Bahan yang sudah ada

Service buah yang sudah dibuat sejauh ini belum tentu jadi keputusan
final. Daftar ini hanya inventaris supaya brainstorming tidak mulai
dari nol buta:

- `sanca` — IAM (login, JWT, RBAC per app)
- `salak` — stok per SKU per lokasi, movement, event outbox
- `lime` — jurnal dan ledger
- `orange` — sales order (masih scaffold)
- `belimbing` — procurement PO sampai GR (fase awal)
- `granate` — CMS lama yang sekarang juga menampung katalog produk
- `pomace` — kit bersama service Rust (config, auth, telemetry, event)
- `jambu` — infra dev (Postgres, NATS, observability)
- `pome` — dashboard backoffice

## Cara mengarsipkan versi lama

README dan ROADMAP versi Rumman sebelumnya disimpan utuh di branch
`archive/rumman-v0`. Branch itu titik awal sebelum halaman ini ditulis
ulang. Tidak ada file yang dihapus dari sejarah repo.
