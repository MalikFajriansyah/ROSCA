# Arisan On-Chain di Stellar — Proposal & Rencana Build

*Dokumen untuk Idea Submission program Stellar Journey to Mastery (Rise In) + roadmap pengembangan.*

---

## BAGIAN 1 — PROPOSAL IDEA SUBMISSION

### Nama proyek (sementara)
**Arisan On-Chain** — arisan komunitas yang transparan dan tanpa bandar, di atas Stellar.

### Ringkasan satu kalimat
Memindahkan praktik arisan tradisional Indonesia ke smart contract Stellar, sehingga dana dikelola otomatis dan transparan tanpa perlu mempercayai seorang bandar.

### Masalah
Arisan (ROSCA — *rotating savings and credit association*) adalah kebiasaan menabung kolektif yang sangat umum di Indonesia: sekelompok orang menyetor sejumlah uang tiap periode, dan tiap putaran satu anggota menerima total kumpulan. Modelnya berguna, tapi punya titik lemah yang konsisten:

- **Risiko bandar.** Uang dipegang satu orang. Ada risiko penggelapan atau bandar kabur dengan dana.
- **Tidak transparan.** Anggota sulit memverifikasi siapa sudah bayar, berapa total pot, dan urutan penerima.
- **Pencatatan manual.** Rawan salah catat dan sengketa.
- **Risiko gagal bayar.** Anggota yang sudah menerima pot bisa berhenti menyetor di putaran berikutnya.
- **Terbatas geografis.** Sulit melibatkan anggota keluarga/diaspora yang berada di luar kota atau luar negeri.

### Solusi
Aplikasi arisan di mana **smart contract Soroban yang memegang dan mengatur dana**, bukan manusia. Kontrak menyimpan setoran dalam stablecoin, menegakkan jadwal kontribusi, dan mengeksekusi pembayaran pot ke penerima giliran secara otomatis. Semua transaksi terekam on-chain dan bisa diaudit siapa pun.

### Kenapa Stellar
- **Biaya transaksi sangat rendah** (di bawah 1 sen) — krusial karena nominal arisan bisa kecil; biaya gas tinggi akan membunuh model ini.
- **Settlement cepat** — pot diterima nyaris instan.
- **Stablecoin (USDC) native di Stellar** — anggota berurusan dengan nilai stabil, bukan aset volatil.
- **Misi Stellar = inklusi keuangan & pembayaran** — sangat selaras dengan area prioritas program (payments, stablecoins, financial tooling).

### Target pengguna
Komunitas, keluarga, grup kantor, dan komunitas online di Indonesia yang sudah menjalankan arisan tetapi menginginkan transparansi, dan/atau ingin melibatkan anggota yang tersebar secara geografis.

### Fitur inti (MVP)
1. **Buat grup arisan** — tentukan nominal kontribusi, jumlah anggota, frekuensi (mingguan/bulanan), dan metode urutan penerima.
2. **Gabung & setor** — anggota join dan menyetor tiap putaran lewat wallet (Freighter).
3. **Escrow & distribusi otomatis** — kontrak menahan dana, lalu otomatis mentransfer pot ke penerima putaran tersebut.
4. **Dashboard transparan** — status pembayaran tiap anggota, total pot saat ini, penerima berikutnya, dan riwayat lengkap.
5. **Proteksi gagal bayar** — deposit jaminan saat join, ditahan kontrak sebagai pengaman.

### Pembeda
- **Vs arisan tradisional:** tanpa bandar pemegang dana, transparan, bisa lintas kota/negara.
- **Vs aplikasi fintech biasa:** kustodi dana bersifat *trustless* (dipegang kontrak, bukan perusahaan), dan tiap kejadian terbukti on-chain.

### Risiko & mitigasi
| Risiko | Mitigasi |
|---|---|
| Anggota berhenti bayar setelah menerima pot | Deposit jaminan saat join; urutan penerima dirancang agar berisiko tinggi menerima belakangan; sistem reputasi di iterasi lanjutan |
| Pengguna awam belum punya wallet/crypto | Onboarding sederhana, panduan Freighter, mulai dengan testnet untuk edukasi |
| Pertimbangan regulasi | Diposisikan sebagai *tool tabungan komunitas* berbasis stablecoin, bukan produk investasi |
| Kompleksitas keacakan urutan on-chain | MVP pakai urutan tetap/disepakati di awal, hindari randomness on-chain dulu |

### Roadmap pasca-MVP (selaras struktur belt)
- **MVP (Green Belt):** alur lengkap di testnet, satu grup arisan berjalan penuh.
- **Skala (Blue Belt):** beberapa grup berjalan, kumpulkan 50 user, perbaiki dari feedback.
- **Mainnet (Black Belt):** rilis ke Stellar Mainnet, 20+ user mainnet asli, review/audit keamanan, fitur lanjutan (reputasi, notifikasi, urutan lelang).

---

## BAGIAN 2 — RENCANA BUILD

### Arsitektur & tech stack

| Lapisan | Teknologi | Catatan untukmu |
|---|---|---|
| Smart contract | **Soroban (Rust)** | Logika inti arisan. Ini area baru — kesempatan masuk ke Rust |
| Backend | **Spring Boot + java-stellar-sdk** | Orkestrasi, indexing event, notifikasi, manajemen user, data off-chain. Zona kuatmu |
| Frontend | **React/Next.js + @stellar/stellar-sdk** | UI + koneksi wallet |
| Wallet | **Freighter** | Ekstensi browser untuk tanda tangan transaksi |
| Database | **PostgreSQL** | Hanya data off-chain (metadata grup, profil, notifikasi). Uang & state kritis tetap on-chain |
| Network | **Testnet → Mainnet** | Mulai testnet (didanai Friendbot), pindah mainnet di Black Belt |

**Prinsip pemisahan on-chain vs off-chain:** semua yang menyangkut uang dan kebenaran (saldo pot, siapa sudah setor, giliran penerima) ada di kontrak. Database hanya menyimpan hal yang tidak perlu trustless (nama grup, foto profil, preferensi notifikasi). Ini menjaga biaya rendah dan tetap transparan.

### Desain smart contract (konseptual)

**State per grup:**
- `admin`, `token` (alamat aset stablecoin), `contribution_amount`, `num_members`, `round_duration`
- `members` (daftar alamat), `payout_order` (urutan giliran)
- `current_round`, `paid_this_round` (siapa sudah setor), `pot_balance`

**Fungsi utama:**
```
create_group(admin, token, amount, num_members, round_duration, payout_order)
join(group_id, member)              // sekaligus setor deposit jaminan
contribute(group_id, member)        // setoran tiap putaran
execute_payout(group_id)            // jika semua sudah bayar: transfer pot ke penerima giliran, lalu naik round
get_group_state(group_id)           // baca status (untuk dashboard)
```

**Keputusan desain yang perlu kamu ambil di awal:**
1. **Urutan penerima** — tetap/disepakati (paling sederhana, rekomendasi MVP) vs acak (butuh sumber randomness, hindari dulu).
2. **Proteksi default** — besaran deposit jaminan dan apa yang terjadi jika seseorang gagal bayar (pot tetap jalan dari deposit, anggota nakal di-flag).
3. **Token** — pakai token uji di testnet, ganti ke USDC di mainnet.

### Roadmap bertahap (dipetakan ke belt + perkiraan waktu)

> **Catatan waktu:** program berjalan hingga **31 Agustus 2026**. Per pertengahan Juni, tersisa sekitar **11 minggu**. Target realistis untuk solo builder: tuntas sampai **Orange/Green Belt dengan MVP testnet yang solid + mulai akuisisi user**. Black Belt (mainnet + audit + 20 user) sebaiknya jadi target lanjutan, bukan dipaksakan dalam 11 minggu.

**Fase 0 — Fondasi (≈ 1 minggu)**
- Setup: Rust + Stellar CLI, Freighter (testnet), wallet didanai Friendbot.
- Selesaikan tutorial resmi Soroban (counter, token contract) di developers.stellar.org.
- Tujuan: paham siklus build → deploy → invoke kontrak.

**Fase 1 — White Belt (≈ 1 minggu)**
- Bangun primitif: buat wallet, cek saldo, kirim transaksi pertama di testnet.
- Untuk arisan: implementasikan alur "anggota menyetor ke sebuah alamat" sebagai latihan.

**Fase 2 — Yellow Belt (≈ 2–3 minggu)**
- Tulis kontrak Soroban inti arisan: `create_group`, `join`, `contribute`, `execute_payout`.
- Tangani multi-wallet (banyak anggota), dan sinkronisasi event (Spring mendengarkan event kontrak untuk update dashboard).
- Ini bagian terberat secara teknis — alokasikan waktu paling banyak di sini.

**Fase 3 — Orange Belt (≈ 2 minggu)**
- Rangkai jadi mini dApp utuh: frontend React + Freighter, backend Spring untuk indexing, satu grup arisan bisa berjalan penuh end-to-end di testnet.
- Tulis test kontrak (Soroban punya framework test bawaan — terasa familiar untuk gaya TDD).
- Deploy & dokumentasi.

**→ Idea Submission** (gunakan Bagian 1 dokumen ini).

**Fase 4 — Green Belt / MVP (≈ 2–3 minggu)**
- Poles jadi MVP production-ready: error handling, UX onboarding wallet, dashboard rapi, proteksi deposit jaminan aktif.

**Fase 5+ — Blue & Black Belt (pasca program / lanjutan)**
- Akuisisi 50 user (mulai dari satu grup arisan nyata berisi teman/keluarga — keunggulan ide ini: satu grup = banyak user sekaligus).
- Pitch deck + demo.
- Migrasi ke mainnet, USDC asli, audit keamanan, fitur lanjutan.

### Strategi akuisisi user (pembeda utama)
Karena arisan secara alami berbasis grup, **satu grup nyata yang kamu jalankan bersama teman/keluarga sudah menyumbang banyak user sekaligus**. Mulai dari lingkaranmu sendiri sebagai grup percontohan, dokumentasikan jalannya di Twitter proyek (syarat Black Belt), lalu ajak grup kedua dan ketiga. Ini jauh lebih realistis daripada mencari 50 user acak untuk dApp biasa.

### Sumber belajar yang relevan di sepanjang jalan
- **developers.stellar.org** — dokumentasi & tutorial Soroban resmi (prioritas utama).
- **Rust Book** (doc.rust-lang.org/book) — untuk dasar Rust, fokus ke kepemilikan/ownership dan struct/enum.
- **Stellar Quest** — belajar Stellar bergaya gamified.
- **java-stellar-sdk** (GitHub) — untuk sisi backend Spring-mu.