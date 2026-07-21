# Riset Sekunder Pra-Discovery: Adaptive Business Platform (Indonesia)

*Baseline insight & expected patterns sebelum 30-50 interview lapangan (Phase 1 Discovery). Fokus: SMB/UMKM & mid-market multi-cabang (F&B chain, retail, jasa, distribusi).*

## TL;DR
- **Tesis inti Abe ("every business evolves, their software should evolve with them") didukung kuat oleh bukti sekunder** — mayoritas UMKM/mid-market Indonesia menjalankan operasi lewat kombinasi Excel + WhatsApp + SaaS parsial yang tidak terintegrasi, dengan workaround manual di mana-mana. Dari tiga hipotesis, **H2 (selalu ada workaround) SANGAT KUAT; H1 SEDANG (ada bukti kontra); H3 LEMAH-SEDANG (perlu diuji lapangan).**
- **Pemicu perubahan operasional 2024-2026 sangat konkret dan bertubi-tubi**: Coretax (Jan 2025), kenaikan UMP rata-rata 6,5% (2025) plus formula baru PP 49/2025, PPN 12%, dan tekanan margin. Ini "amunisi" terkuat untuk tesis — bisnis dipaksa berubah oleh faktor eksternal yang tidak mereka kontrol, dan sistem kaku memperparah.
- **Titik buta bukti sekunder yang paling penting: TIDAK ADA angka churn/abandonment/switching SaaS spesifik Indonesia.** Ini justru area yang HARUS digali mendalam di interview lapangan, bukan diasumsikan.

## Tentang Bisnis (Business Landscape)

Indonesia memiliki lebih dari 64 juta UMKM yang menyumbang ~61% PDB (setara Rp9.580 triliun per data Agustus 2023) dan menyerap ~97% tenaga kerja nasional. Struktur sangat timpang: sekitar 98,67% adalah usaha mikro yang secara agregat hanya menyumbang ~37,8% PDB — artinya segmen dengan kompleksitas operasional nyata jauh lebih sedikit dari angka total.

**Definisi legal (PP 7/2021, turunan UU Cipta Kerja):**
- Usaha kecil: modal Rp1-5 miliar / omzet Rp2-15 miliar/tahun, ~10-30 karyawan.
- Usaha menengah: modal Rp5-10 miliar / omzet Rp15-50 miliar/tahun, umumnya 50-150 karyawan, struktur organisasi lebih tertata.

**Tingkat digitalisasi — hati-hati membaca angka.** Klaim pemerintah ~25,5 juta UMKM "go digital" per Juli 2024 (Kemenkop UKM) mayoritas berarti "berjualan online / pakai QRIS", **bukan** digitalisasi operasional internal. Angka yang lebih jujur untuk operasional:
- BPS 2023: baru 41,51% pelaku usaha memanfaatkan e-commerce.
- Permendag 2023: adopsi digital UMKM hanya ~33,6%.
- BI 2023: hanya ~41% punya literasi digital dasar.
- Konsentrasi timpang: 59% UMKM digital di Pulau Jawa; Indonesia Timur hanya 9%.

QRIS sebagai proxy adopsi pembayaran digital sangat masif: **57 juta pengguna dan 39,3 juta merchant (93,16% UMKM) hingga Semester I 2025, dengan 6,05 miliar transaksi senilai Rp579 triliun** (Bank Indonesia, siaran pers 4 Agustus 2025, Deputi Gubernur Filianingsih Hendarta), mencapai 59,53 juta pengguna akhir 2025. Tapi ini adalah *payment layer*, bukan *operations layer*.

**Implikasi untuk Abe:** Segmen yang benar-benar punya "software yang harus berevolusi" adalah usaha kecil-menengah multi-cabang — bukan mikro. Kemungkinan hanya beberapa ratus ribu unit, bukan puluhan juta. **TAM riil untuk Adaptive Business Platform jauh lebih kecil dari narasi "64 juta UMKM".** Jangan tertipu angka agregat; segmentasi tajam di interview (jumlah cabang, jumlah karyawan, kompleksitas SKU) wajib.

## Tentang Perubahan (Change)

Pemicu perubahan operasional 2024-2026 sangat kuat dan terdokumentasi. Ini adalah bagian dengan bukti eksternal paling tajam:

1. **Coretax (1 Jan 2025)** — sistem inti administrasi pajak baru DJP yang kacau saat peluncuran. Dampak likuiditas nyata: menurut Analis Kebijakan Ekonomi Apindo **Ajib Hamdani (14 Mei 2025), sebelum Coretax penerbitan faktur via e-Faktur mencapai 60 juta/bulan, turun menjadi ~30-40 juta** — *"Artinya setengah tagihan-tagihan itu enggak bisa dilakukan dengan baik,"* membuat cash flow pengusaha bermasalah sepanjang kuartal I-2025. **DJP mengidentifikasi 22 permasalahan pada sistem Coretax** (dari 21 proses bisnis utama, hanya 3 yang tuntas). DJP akhirnya menjalankan sistem lama (legacy) paralel dan meniadakan sanksi keterlambatan. Ini memaksa perubahan proses faktur/pelaporan di hampir semua PKP.
2. **Kenaikan UMP rata-rata 6,5% (2025)** — diumumkan Presiden Prabowo Subianto 29 November 2024: *"Kita ambil keputusan untuk menaikkan rata-rata upah minimum nasional pada tahun 2025 sebesar 6,5 persen"* (dari usulan awal Menaker Yassierli 6%), menaikkan rata-rata UMP dari Rp3.113.359 menjadi Rp3.315.727. Ditambah **formula baru PP 49/2025** (inflasi + pertumbuhan ekonomi × alfa 0,5-0,9). Apindo & Kadin menyatakan banyak anggota "tidak sanggup membayar." Memaksa perubahan struktur payroll, manajemen shift, dan efisiensi tenaga kerja.
3. **PPN 12%** dan dinamika insentif pajak UMKM PPh Final 0,5% (diperpanjang via PP 20/2026) — memaksa perubahan harga jual, skema pencatatan, dan perhitungan margin.
4. **Perubahan perilaku konsumen pasca-pandemi**: pergeseran ke omnichannel (dine-in + GoFood/GrabFood/ShopeeFood), adopsi QRIS masif, dan tekanan kenaikan biaya logistik pada margin.

**Implikasi:** Frekuensi *regulatory shock* di Indonesia sangat tinggi dan datang dari faktor eksternal yang tak terkendali bisnis. Ini adalah pembuka konkret terbaik di interview. **Probe: "Ceritakan persis apa yang terjadi ke sistem/proses Anda saat Coretax mulai berlaku / saat UMP naik / saat harus sesuaikan PPN. Siapa yang mengerjakan penyesuaiannya, berapa lama?"**

## Tentang Software (Software Stack)

Stack tipikal adalah tumpukan *point-solution* yang tidak saling terintegrasi:
- **POS**: Moka (~30 ribu merchant, ~2/3 F&B), Majoo (>30 ribu UMKM), Pawoon, Qasir, Kasir Pintar (>1 juta pengguna), Olsera, iSeller, Accurate POS, Nutapos.
- **Akuntansi**: Accurate, Mekari Jurnal, Zahir, Kledo, BukuKas.
- **HR/Payroll**: Mekari Talenta (>35 ribu perusahaan, 1 juta pengguna), Gadjian, GreatDay HR, GajiHub — tier UMKM Rp10-30k/karyawan/bulan.
- **ERP**: Odoo (paling dominan di mid-market), SAP Business One, HashMicro, MASERP.

**Yang masih di Excel**: pembukuan, laporan keuangan, rekap stok, HPP, laporan konsolidasi antar cabang. Bukti kuantitatif kunci — **OCBC Business Fitness Index 2024 (riset PT Bank OCBC NISP Tbk bersama NielsenIQ, dirilis 17 Agustus 2024): dari 77% pelaku UMKM yang sudah melakukan pembukuan, "sebanyak 77% dari mereka masih melakukannya secara manual"; skor kesehatan finansial UMKM 48 — kategori "waspada", naik dari 43,8, masih jauh dari skor ideal 75.** BPS 2021: ~70% UMKM tidak punya laporan keuangan memadai.

> *Catatan presisi: angka "77%" di survei OCBC dipakai dua kali dengan arti berbeda — 77% UMKM sudah membukukan, DAN 77% dari yang membukukan itu masih manual. Media umum menyederhanakannya menjadi "77% UMKM masih manual." Gunakan versi presisi saat mengutip.*

**Yang masih di WhatsApp**: pemesanan ke supplier, koordinasi antar cabang, approval, laporan harian dari outlet ke owner, dan komunikasi tim internal. WhatsApp adalah *workflow layer* de facto. **Indonesia adalah pasar WhatsApp terbesar ke-3 dunia dengan 112 juta pengguna aktif (di bawah India dan Brasil), per World Population Review, saat WhatsApp tembus 3 miliar pengguna global Q1 2025; We Are Social/Meltwater mencatat 91,3% pengguna internet Indonesia usia 16+ aktif memakai WhatsApp.** Satu studi lapangan (UMKM kuliner Bogor) secara eksplisit menemukan sistem pencatatan "terbagi antara Excel, Manager.io, dan WhatsApp" — persis pola glue/workflow yang jadi "enemy" Abe.

**Frustrasi umum yang dilaporkan** (dari review Play Store & artikel perbandingan):
- **Biaya langganan per outlet** — POS seperti Moka/Majoo/Pawoon menagih sekitar Rp299.000 per outlet per bulan; makin banyak cabang makin mahal. Sumber komparasi (Kasir Pintar, 2023) mencatat sebagai kelemahan Moka: *"Biaya berlangganan bulanan hanya berlaku untuk satu cabang usaha."* Vendor pesaing (Atureen) membingkai sebagai pain: *"Aplikasi kasir multi cabang dari pesaing umumnya menghitung biaya per outlet, sehingga tagihan bulanan naik setiap kali Anda membuka cabang baru."* Ini keluhan berulang khusus bisnis multi-cabang — target segmen Abe.
- **POS tidak terintegrasi penuh ke akuntansi/ERP** (mis. Moka & Majoo tidak punya integrasi ERP enterprise langsung; butuh input ulang).
- **Fitur lanjutan (laporan detail, pengaturan pajak, backup otomatis) dikunci di paywall.**
- **Kustomisasi terbatas** — "tidak semua kebutuhan bisnis terpenuhi fitur standar."
- **Ketergantungan koneksi internet & banyak bug** (mis. review Kasir Pintar di Play Store: *"the app still have a lot of bugs, like 'A LOT'"*).
- **Support kurang responsif untuk produk asing** (Loyverse, Square, Vend).

**Implikasi:** Inti "enemies" Abe (Excel sebagai glue, WhatsApp sebagai workflow) bukan anomali, melainkan kondisi *default*. Bukti sangat kuat — tak perlu banyak waktu membuktikan ulang di lapangan; fokus pada kedalaman kuantitatif.

## Tentang Proses/SOP (Process Change)

Ketika SOP atau proses berubah, inilah yang terjadi ke sistem:
- **Odoo**: implementasi standar 2-4 bulan; kompleks 4-8 bulan. Yang mengejutkan (dan menguatkan tesis Abe): best practice vendor (Proweb, DigiSolf, Arkana) justru menyarankan **HINDARI custom development** dan pakai modul standar demi kecepatan/biaya/kemudahan upgrade. Artinya, praktik industri saat ini adalah **memaksa bisnis menyesuaikan proses ke software, bukan sebaliknya** — persis "enemy" yang Abe serang.
- **Siapa yang mengubah**: mayoritas bergantung ke vendor/konsultan eksternal. Penyebab kegagalan ERP di Indonesia yang paling sering dikutip: ketergantungan pada konsultan sehingga perusahaan "tidak punya kendali penuh" dan harus menunggu vendor untuk perubahan kecil sekalipun (mis. mengubah satuan default atau kode pajak). Turbit (2005) dan literatur lokal menegaskan mismatch *business process* sebagai akar kegagalan.
- **Biaya/waktu**: Odoo Enterprise ~Rp380k/user/bulan + biaya implementasi terpisah (analisis kebutuhan, konfigurasi, migrasi data, training, kustomisasi). Banyak perusahaan mengalami "sticker shock" karena biaya tersembunyi.
- **Kustomisasi vs upgrade**: kustomisasi ke *core* menyulitkan upgrade; vendor menyarankan kustomisasi sebagai modul terpisah — kompleksitas teknis yang jarang dimiliki UMKM secara internal.

**Bukti rigiditas & vendor lock-in**: konsultan IT lokal (521indonesia, Mei 2026) merangkum kekhawatiran umum bisnis Indonesia terhadap langganan software: *"Data makin terkunci, Integrasi makin kompleks, Migrasi makin mahal"* dan menyimpulkan bisnis "anti: Ketergantungan, Kenaikan biaya tak terkontrol, Vendor lock-in." Vendor (Zahir, HashMicro) menggambarkan migrasi software sebagai berisiko *"kehilangan histori transaksi, retraining staf, berminggu-minggu hingga berbulan-bulan."*

**Titik lemah bukti (PENTING):** **TIDAK ADA angka churn/abandonment/switching SaaS terkuantifikasi spesifik Indonesia** di sumber publik. Yang tersedia hanya pernyataan konsultan/vendor (kualitatif) dan statistik *non-adopsi* (BCG 2022: hambatan modal 28,8%, literasi digital 27%; Kemenkop 2022: hanya ~20% UMKM adopsi teknologi digital) — yang mengukur hal berbeda (belum mulai, bukan berhenti/pindah). **Ini gap terbesar dan area interview lapangan yang paling bernilai.**

## Tentang Keputusan (Decisions)

Data/laporan yang paling sering diminta owner: **penjualan harian, arus kas, stok/inventory, absensi/payroll, laba per cabang, HPP/food cost per menu.**

Realitas: karena data tersebar di Excel + WA + POS terpisah, laporan konsolidasi lambat dan sering baru tersedia akhir bulan (setelah akuntan merekap manual). Bukti akademik konsisten:
- Studi 120 UMKM kuliner (Jakarta, Bandung, Surabaya): keputusan bisnis "masih didominasi intuisi", akuntansi terbatas pada pencatatan kas sederhana; **hanya 18% UMKM punya pencatatan keuangan memadai.**
- Studi fenomenologi: pemilik UMKM "mengelola keuangan secara intuitif dan adaptif berdasarkan pengalaman pribadi."
- Owner multi-cabang tidak bisa melihat kondisi real-time tanpa hadir fisik di outlet — poin pemasaran berulang vendor (Zahir, Accurate, Mekari).

**Implikasi:** "Keterlambatan data → keputusan telat/buruk" adalah pain point nyata, tapi bukti sekunder-nya masih agak umum/anekdotal — belum ada angka waktu-tunggu yang solid. **Probe kuantitatif: "Berapa lama dari Anda minta laporan konsolidasi sampai dapat? Keputusan spesifik apa yang pernah telat/salah karena data telat?"**

## Penutup / Magic Wand

Sintesis dari review, keluhan, dan pola pemasaran vendor — jika owner Indonesia bisa mengubah satu hal soal software mereka:
1. **Integrasi** — satu sumber kebenaran; POS + akuntansi + stok + HR nyambung otomatis tanpa input ulang (paling sering diinginkan).
2. **Harga tidak per-outlet** — model yang tidak menghukum ekspansi cabang.
3. **Laporan real-time dari mana saja** — dashboard multi-cabang di HP tanpa hadir fisik.
4. **Fleksibilitas/kustomisasi tanpa vendor** — bisa mengubah alur/SOP sendiri saat proses berubah.
5. **Support lokal yang responsif.**

Ini memetakan hampir sempurna ke tesis Adaptive Business Platform, khususnya #4. Namun perhatikan: #1 (integrasi) dan #2 (harga) muncul lebih sering & lebih eksplisit dalam keluhan riil dibanding #4 (fleksibilitas) — yang lebih sering jadi *pain vendor/konsultan* daripada *keluhan owner spontan*. Ini sinyal penting untuk positioning.

## Penilaian Hipotesis (H1/H2/H3)

**H1 — Bisnis ingin software yang mengikuti proses mereka > software dengan fitur terlengkap.**
Kekuatan bukti: **SEDANG.** Bukti tidak langsung kuat (keluhan kustomisasi terbatas, ERP dipaksa pakai modul standar, kegagalan ERP karena "sistem tidak fleksibel mengakomodasi kebutuhan unik"). **Tapi ada bukti kontra yang serius**: vendor & konsultan justru merekomendasikan HINDARI kustomisasi demi kecepatan/biaya, dan banyak bisnis secara aktif memilih produk "all-in-one fitur lengkap" (Majoo dipromosikan justru dengan kelengkapan fitur). Pertanyaan yang belum terjawab: apakah owner benar-benar *membayar* untuk fleksibilitas, atau itu preferensi yang diucapkan tapi tidak dibayar (say-do gap)?

**H2 — Perusahaan selalu punya workaround di luar SaaS.**
Kekuatan bukti: **SANGAT KUAT.** Excel + WhatsApp sebagai glue/workflow terdokumentasi luas, termasuk temuan lapangan eksplisit ("terbagi antara Excel, Manager.io, dan WhatsApp"). 77% (dari yang membukukan) masih manual. Ini hampir universal — hipotesis paling aman. **Jangan buang waktu interview membuktikan keberadaannya; gali kedalaman (jumlah, jam/minggu, siapa pemegang, data apa).**

**H3 — Kecepatan perubahan lebih penting daripada jumlah fitur.**
Kekuatan bukti: **LEMAH-SEDANG.** Logis dan didukung konteks (regulatory shock beruntun butuh respons cepat; Odoo yang lama = pain nyata). Tapi **TIDAK ada bukti langsung** bahwa owner memprioritaskan "speed of change" sebagai kriteria beli. Ini hipotesis yang paling perlu diuji lapangan dan paling berisiko salah.

## Sinyal Lanskap Kompetitif (untuk insight discovery, bukan analisis kompetitor penuh)

- **No-code/low-code lokal**: Feedloop (produk Qore; klaim aplikasi custom selesai 1 bulan vs 9 bulan konvensional; sudah pivot rebranding ke Feedloop.AI dan mengejar pendanaan Seri A), Mekari Officeless (diklaim no-code workflow pertama Indonesia). **Sinyal**: permintaan aplikasi custom cepat & murah nyata — tapi Feedloop sendiri menyatakan pasar masih "tahap pengenalan/edukasi" di Indonesia setelah beberapa tahun. Ini *warning sign* soal kecepatan adopsi.
- **Odoo implementers** (Nurosoft, Arkana, Proweb, DigiSolf, Pasindo): banyak & kompetitif — sinyal bahwa mid-market memang butuh sistem yang menyesuaikan proses, tapi saat ini dilayani lewat jalur **mahal & lambat** (jasa implementasi + ketergantungan konsultan).
- **Vertical SaaS**: Runchise (F&B multi-outlet: sentralisasi menu/harga, food cost, procurement terpusat), Nutapos (kuliner, harga fleksibel per-transaksi). **Sinyal**: pemain menang dengan menyelesaikan pain spesifik vertikal — bukan platform generik.

**Implikasi kompetitif:** Celah Abe ada di antara (a) POS/SaaS murah tapi kaku, dan (b) Odoo/ERP fleksibel tapi mahal & lambat. Positioning "Adaptive" = fleksibilitas setara ERP dengan kecepatan/harga setara SaaS. **Tapi ruang ini sudah disasar Feedloop & Mekari Officeless** — diferensiasi Abe harus jelas (vertikal? UX untuk non-teknis? model harga?).

## Implikasi Praktis untuk Interview Lapangan

**Pola yang bisa diharapkan (tinggi kepastian):**
- Hampir semua responden akan punya Excel + WhatsApp workaround (H2). Verifikasi cepat, lalu **gali kedalaman**: berapa banyak spreadsheet, berapa grup WA operasional, berapa jam/minggu untuk rekap, siapa yang pegang.
- Cerita *regulatory shock* (Coretax, UMP, PPN) akan muncul organik — pakai sebagai pembuka konkret, bukan pertanyaan abstrak soal "perubahan."
- Owner akan mengeluh soal harga per-outlet dan laporan yang lambat/tidak real-time.

**Yang HARUS diprobe lebih dalam (bukti sekunder lemah/kosong):**
- **Churn/switching (KOSONG di data)**: Pernah ganti software? Kenapa? Apa yang menghambat pindah (data, biaya, retraining, lock-in)? Berapa biaya & waktu riil?
- **Willingness-to-pay untuk fleksibilitas (H1, ada bukti kontra)**: Bersedia bayar premium untuk software yang bisa diubah sendiri? Atau lebih pilih murah + fitur lengkap standar?
- **Speed of change sebagai kriteria beli (H3, tanpa bukti langsung)**: Saat proses berubah, berapa lama sistem menyusul? Apakah ini pernah jadi alasan konkret membeli/menolak software?
- **Kuantifikasi delay keputusan (Decisions, anekdotal)**: waktu dari minta-ke-dapat data; contoh keputusan yang telat/salah.

**Di mana bukti sekunder sudah kuat (hemat waktu interview):** landscape digitalisasi, stack software populer, keberadaan Excel/WA workaround, pemicu perubahan regulasi. Tak perlu banyak digali ulang.

**Honest challenger note:** Risiko terbesar tesis Abe **bukan** apakah pain-nya nyata — pain-nya sangat nyata dan terdokumentasi baik. Risiko sebenarnya ada dua: **(a)** apakah segmen yang cukup besar mau *membayar* untuk solusi *adaptive* (H1 punya bukti kontra — banyak yang pilih murah/lengkap ketimbang fleksibel), dan **(b)** apakah "adaptive/no-code" benar-benar bisa dijual & dioperasikan owner non-teknis, atau justru tetap butuh vendor/konsultan — yang akan **mengulang persis masalah Odoo** yang ingin Abe pecahkan. Fakta bahwa Feedloop pivot ke AI dan pasar no-code Indonesia masih "tahap edukasi" setelah bertahun-tahun adalah sinyal peringatan yang harus Abe uji langsung: **apakah owner mau dan mampu meng-“evolve” software sendiri, atau mereka hanya ingin seseorang melakukannya cepat & murah untuk mereka?** Jawaban atas pertanyaan ini menentukan apakah Adaptive Business Platform adalah *product* atau *service*.