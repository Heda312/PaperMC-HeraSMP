# Minecraft Economy SMP & SkyBlock — Rancangan Server

> Dokumen rancangan awal untuk server Minecraft Java berbasis Paper, dengan mode Lobby, Survival SMP, dan SkyBlock. Fokus utama adalah sistem ekonomi, pengelolaan pulau, multiplayer, dan kemudahan pengembangan fitur di masa depan.

## 1. Ringkasan Proyek

### 1.1 Tujuan

Membangun server Minecraft yang menyediakan beberapa mode permainan dalam satu ekosistem, dengan fitur:

- Lobby sebagai titik masuk dan pusat navigasi.
- Survival SMP dengan ekonomi dan sistem klaim tanah.
- SkyBlock dengan pulau pribadi dan pulau bersama.
- Saldo ekonomi yang digunakan bersama antar-mode.
- GUI untuk memilih mode dan mengakses fitur penting.
- Sistem rank, prefix, nametag, dan scoreboard.
- Sistem upgrade pulau yang menggunakan uang dalam game.
- Arsitektur yang mudah dikembangkan dengan plugin gratis.

### 1.2 Konsep Utama

| Komponen | Fungsi |
|---|---|
| Lobby | Spawn utama dan navigasi mode |
| Survival SMP | Survival, pembangunan, land claim, dan perdagangan |
| SkyBlock | Pulau pribadi, kerja sama tim, dan upgrade pulau |
| Economy | Saldo pemain dan transaksi |
| Rank & Permission | Pengelolaan hak akses dan prefix |
| GUI | Antarmuka pemilihan mode dan fitur server |

## 2. Arsitektur Server

### 2.1 Arsitektur Tahap Awal

Untuk tahap pertama, gunakan satu server Paper dengan beberapa world dan sistem SkyBlock yang dikelola plugin.

```text
Minecraft Java Client
        |
        v
   Paper Server
        |
        +-- Lobby World
        |     +-- Mode Selector
        |     +-- NPC / GUI
        |     +-- Spawn
        |
        +-- Survival World
        |     +-- Economy
        |     +-- Land Claim
        |     +-- Shop
        |
        +-- SkyBlock System
        |     +-- Island A
        |     +-- Island B
        |     +-- Island C
        |     +-- Island Teams
        |     +-- Island Upgrades
        |
        +-- Shared Services
              +-- Economy Provider
              +-- LuckPerms
              +-- PlaceholderAPI
              +-- TAB / Scoreboard
```

**Catatan arsitektur:** pulau SkyBlock tidak harus berupa world terpisah untuk setiap pemain. Plugin SkyBlock mengelola pulau-pulau pada area berbeda dalam world yang dikelolanya, beserta proteksi dan keanggotaan tim.

### 2.2 Pengembangan Masa Depan

Jika jumlah pemain bertambah, server dapat dipisah menjadi beberapa server yang dihubungkan menggunakan Velocity.

```text
Minecraft Clients
       |
       v
    Velocity
       |
       +-- Lobby Server
       +-- Survival Server
       +-- SkyBlock Server
```

Pada arsitektur multi-server, ekonomi bersama memerlukan penyimpanan dan integrasi ekonomi lintas-server yang kompatibel. Saldo dari satu plugin ekonomi lokal tidak otomatis tersinkronisasi.

## 3. Sistem Lobby dan Pemilihan Mode

### 3.1 Alur Pemain

1. Pemain bergabung ke server.
2. Pemain muncul di Lobby.
3. Pemain membuka menu pemilihan mode melalui kompas, NPC, atau item khusus.
4. Pemain memilih Survival atau SkyBlock.
5. Sistem menjalankan proses masuk ke mode yang dipilih.
6. Pemain dapat kembali ke Lobby melalui perintah atau GUI.

### 3.2 Rancangan GUI

| Menu | Aksi |
|---|---|
| Survival SMP | Masuk ke spawn Survival |
| SkyBlock | Membuka pilihan pulau atau membuat pulau |
| Undangan SkyBlock | Melihat dan mengelola undangan yang diterima |
| Profil | Menampilkan rank dan saldo |
| Kembali ke Lobby | Kembali ke spawn utama |

GUI harus memiliki pesan yang jelas ketika mode sedang tidak tersedia, pemain belum memiliki pulau, atau pemain tidak memenuhi persyaratan untuk masuk.

### 3.3 Persyaratan

- Pemilihan mode tidak boleh menghapus inventory atau data pemain secara tidak sengaja.
- Pemain yang belum memiliki pulau dapat membuat pulau baru.
- Pemain yang sudah memiliki pulau dapat masuk ke pulau miliknya.
- Pemain yang memiliki undangan dapat menerima atau menolak undangan.
- Proses teleportasi harus menggunakan perintah atau API plugin yang sesuai.

## 4. Sistem Ekonomi Bersama

### 4.1 Konsep

Pemain memiliki satu saldo utama yang dapat digunakan di Survival maupun SkyBlock.

Contoh:

- Pemain mendapatkan uang dari aktivitas Survival.
- Uang tersebut dapat digunakan untuk membeli item atau mengklaim tanah.
- Pemain menggunakan saldo yang sama untuk upgrade pulau SkyBlock.
- Transaksi dan perubahan saldo harus konsisten.

### 4.2 Fitur Ekonomi

- Melihat saldo.
- Mengirim uang kepada pemain lain.
- Mendapatkan uang melalui aktivitas permainan.
- Menjual item melalui shop.
- Membeli item dengan uang.
- Membayar klaim tanah Survival.
- Membeli upgrade SkyBlock.

### 4.3 Ketentuan Teknis

Gunakan satu penyedia ekonomi yang kompatibel dengan plugin terkait. Vault atau implementasi API yang kompatibel berfungsi sebagai penghubung, bukan otomatis sebagai penyimpan saldo.

Hindari konfigurasi ekonomi yang terpisah untuk setiap world apabila tujuan server adalah memiliki saldo bersama.

## 5. Sistem Survival SMP

### 5.1 Fitur Utama

- Survival multiplayer.
- Pembangunan rumah dan fasilitas.
- Sistem land claim berbayar.
- Shop untuk jual-beli item.
- Rank dan permission.
- Scoreboard dengan informasi pemain dan saldo.

### 5.2 Land Claim

Pemain dapat mengklaim area tanah menggunakan uang dalam game.

Parameter yang perlu dikonfigurasi:

| Parameter | Keterangan |
|---|---|
| Harga klaim | Biaya untuk membuat klaim |
| Batas klaim | Maksimal jumlah klaim per pemain |
| Ukuran klaim | Ukuran area yang dapat dilindungi |
| Ekspansi | Biaya untuk memperbesar klaim |
| Proteksi | Mencegah pemain lain membangun atau merusak area tanpa izin |

Harga, ukuran, dan batas klaim akan ditentukan saat konfigurasi server.

## 6. Sistem SkyBlock

### 6.1 Pulau Pribadi

Setiap pemain dapat membuat dan memiliki pulau sendiri.

Fitur yang dibutuhkan:

- Membuat pulau baru.
- Masuk ke pulau milik sendiri.
- Proteksi area pulau.
- Mengelola anggota pulau.
- Upgrade ukuran atau batas pulau.
- Pengembangan pulau tanpa menghapus bangunan yang sudah ada.

### 6.2 Pulau Bersama

Sistem pulau mendukung beberapa pemain yang bekerja sama dalam satu pulau.

Contoh:

```text
Pulau Raul
    |
    +-- Raul (Owner)
    +-- Alex (Member)
    +-- Budi (Member)
    +-- Dika (Member)
```

Anggota bekerja pada pulau yang sama, berbagi ruang pembangunan, dan mengembangkan fasilitas bersama sesuai permission.

### 6.3 Perbedaan Keanggotaan

| Metode | Tujuan | Status pulau pribadi |
|---|---|---|
| Team Invite | Bergabung sebagai anggota tim pulau | Pulau anggota yang menerima undangan dapat terhapus |
| Trust | Memberikan akses untuk membantu pulau | Tetap memiliki pulau sendiri |
| Co-op | Memberikan akses kerja sama sesuai dukungan plugin | Tetap memiliki pulau sendiri |

Detail permission, batas anggota, dan perintah perlu disesuaikan dengan versi BentoBox/BSkyBlock yang digunakan.

## 7. Sistem Invite SkyBlock

### 7.1 Skenario Utama

Pemain yang berada di Lobby dapat diundang ke pulau pemain lain tanpa harus masuk ke world SkyBlock terlebih dahulu.

Contoh:

```text
Raul berada di pulau SkyBlock
              |
              v
Raul mengundang Alex
              |
              v
Alex berada di Lobby
              |
              v
Alex menerima notifikasi undangan
              |
              v
Alex membuka GUI Undangan SkyBlock
              |
        +-----+-----+
        |           |
      Terima       Tolak
        |           |
        v           v
  Gabung tim    Undangan ditutup
        |
        v
Teleport ke pulau Raul
```

### 7.2 Aturan Undangan

- Hanya owner atau pemain dengan permission yang sesuai yang dapat mengundang anggota.
- Pemain yang diundang harus online.
- Undangan memiliki masa berlaku yang dapat dikonfigurasi jika didukung.
- Pemain dapat menerima atau menolak undangan.
- Sistem memeriksa batas anggota sebelum undangan diterima.
- Pemain tidak boleh bergabung jika tim sudah mencapai batas anggota.
- Pemain yang sudah menjadi anggota tim lain harus mengikuti aturan perpindahan tim.
- Pemain yang sudah memiliki pulau harus mendapat peringatan sebelum menerima undangan yang dapat menghapus pulau lamanya.

### 7.3 GUI Undangan

Menu undangan dapat menampilkan:

- Nama pengundang.
- Nama atau identitas pulau tujuan.
- Waktu kedaluwarsa, jika tersedia.
- Tombol Terima.
- Tombol Tolak.
- Konfirmasi tambahan apabila menerima undangan berpotensi menghapus pulau pribadi.

**Prioritas implementasi:** gunakan sistem tim dan undangan bawaan BSkyBlock terlebih dahulu. GUI khusus dapat dibuat kemudian menggunakan API atau mekanisme integrasi yang didukung plugin.

## 8. Sistem Upgrade Pulau

### 8.1 Tujuan

Pemain dapat memperbesar area pulau atau meningkatkan kapasitasnya menggunakan uang dalam game.

### 8.2 Konsep Upgrade

| Level | Radius ilustratif | Harga ilustratif |
|---|---:|---:|
| Starter | 20 blok | Gratis |
| Level 2 | 30 blok | $5.000 |
| Level 3 | 40 blok | $15.000 |
| Level 4 | 50 blok | $35.000 |

Angka tersebut merupakan contoh awal untuk balancing, bukan nilai bawaan plugin.

### 8.3 Perilaku Upgrade

- Upgrade memperluas batas area yang boleh digunakan.
- Bangunan, chest, tanaman, dan blok yang sudah ada tetap berada di tempatnya.
- Area tambahan menjadi area pembangunan yang diizinkan.
- Biaya upgrade diambil dari saldo pemain atau saldo tim sesuai keputusan desain.
- Upgrade tidak boleh menimpa atau menghapus bangunan yang sudah ada.

### 8.4 Catatan Teknis

Ukuran proteksi pulau dan ukuran fisik pulau tidak selalu sama. Dukungan peningkatan ukuran perlu diperiksa pada versi plugin atau addon yang digunakan. Jika tidak tersedia, diperlukan addon atau plugin khusus.

## 9. Rank, Permission, dan Tampilan

### 9.1 Fitur

- Rank pemain.
- Prefix pada chat dan nametag.
- Tab list dengan prefix.
- Scoreboard.
- Informasi saldo.
- Jumlah pemain online.
- Permission untuk fitur tertentu.

### 9.2 Contoh Scoreboard

```text
     SERVER SMP
-------------------
Rank     : Member
Balance  : $10,500
Online   : 24
Mode     : SkyBlock
Island   : Raul
-------------------
```

Data yang ditampilkan harus menggunakan placeholder yang valid dari plugin terkait.

## 10. Rekomendasi Plugin

Seluruh pilihan berikut merupakan kandidat plugin gratis; kompatibilitas harus diperiksa terhadap versi Minecraft dan Paper yang benar-benar dipakai.

| Plugin | Peran |
|---|---|
| Paper | Server Minecraft utama |
| EssentialsX | Perintah umum dan kandidat penyedia ekonomi |
| Vault atau implementasi kompatibel | Penghubung ekonomi |
| LuckPerms | Rank dan permission |
| TAB | Nametag, prefix, tab list, dan scoreboard |
| PlaceholderAPI | Placeholder untuk tampilan dinamis |
| Multiverse-Core | Mengelola beberapa world |
| BentoBox | Fondasi sistem game berbasis pulau |
| BSkyBlock | Mode SkyBlock |
| EconomyShopGUI | GUI jual-beli item |
| Plugin GUI, misalnya CommandPanels | Menu pemilihan mode |
| Plugin land claim | Proteksi dan klaim tanah Survival |

Referensi:

- Paper: https://papermc.io/downloads/paper
- EssentialsX: https://hangar.papermc.io/EssentialsX/Essentials/
- LuckPerms: https://luckperms.net/download
- TAB: https://modrinth.com/plugin/tab-was-taken
- PlaceholderAPI: https://modrinth.com/plugin/placeholderapi
- Multiverse-Core: https://modrinth.com/plugin/multiverse-core
- BentoBox: https://docs.bentobox.world/
- BSkyBlock: https://github.com/BentoBoxWorld/BSkyBlock/releases
- EconomyShopGUI: https://www.spigotmc.org/resources/economyshopgui.69927/

Plugin GUI dan land claim perlu dipilih setelah menguji kompatibilitas versi, perintah, permission, serta integrasinya dengan ekonomi.

## 11. Keamanan dan Konsistensi Data

- Lindungi Lobby agar pemain tidak dapat membangun atau merusak blok.
- Pastikan akses pulau dibatasi berdasarkan owner, anggota, dan permission.
- Validasi saldo sebelum setiap transaksi.
- Hindari pengurangan saldo ganda ketika pemain melakukan upgrade atau transaksi.
- Pastikan undangan tidak dapat digunakan setelah kedaluwarsa atau dibatalkan.
- Berikan konfirmasi sebelum tindakan yang dapat menghapus pulau.
- Cadangkan world, konfigurasi, dan data plugin secara berkala.
- Uji plugin pada server staging sebelum diterapkan ke server utama.

## 12. Tahapan Implementasi

### Fase 1 — Fondasi Server

- [x] Menyiapkan Paper dan Java yang kompatibel.
- [x] Mengonfigurasi Lobby dan Survival.
- [x] Menguji perpindahan antar-world.
- [ ] Memasang permission dan ekonomi dasar.

### Fase 2 — Survival SMP

- [ ] Memasang land claim.
- [ ] Mengatur harga dan batas klaim.
- [ ] Mengonfigurasi shop.
- [ ] Membuat scoreboard dan prefix.

### Fase 3 — SkyBlock

- [ ] Memasang BentoBox dan BSkyBlock.
- [ ] Menguji pembuatan dan akses pulau.
- [ ] Menguji sistem tim dan undangan.
- [ ] Mengatur batas anggota pulau.

### Fase 4 — Lobby GUI

- [ ] Membuat menu pemilihan mode.
- [ ] Menambahkan akses ke Survival dan SkyBlock.
- [ ] Menambahkan GUI undangan SkyBlock.
- [ ] Menambahkan notifikasi dan konfirmasi.

### Fase 5 — Upgrade dan Balancing

- [ ] Menguji upgrade ukuran pulau.
- [ ] Menentukan harga upgrade.
- [ ] Menguji integrasi saldo dengan semua mode.
- [ ] Menyeimbangkan ekonomi Survival dan SkyBlock.

### Fase 6 — Pengujian dan Rilis

- [ ] Menguji beberapa pemain secara bersamaan.
- [ ] Menguji kasus undangan dan perpindahan tim.
- [ ] Menguji penyimpanan saldo dan data pulau setelah restart.
- [ ] Menyiapkan backup dan prosedur pemulihan.

## 13. Keputusan yang Masih Terbuka

Sebelum implementasi, tentukan:

1. Versi Minecraft dan Paper yang akan dijadikan versi produksi.
2. Apakah semua mode tetap dalam satu server atau nantinya dipisah melalui Velocity.
3. Batas anggota default dan batas berdasarkan rank.
4. Apakah uang upgrade pulau diambil dari saldo owner atau saldo tim.
5. Apakah undangan berlaku sementara dan berapa lama masa berlakunya.
6. Apakah pemain yang keluar dari tim dapat mempertahankan atau memulihkan pulau lamanya.
7. Apakah upgrade hanya memperluas proteksi atau juga mengubah bentuk fisik pulau.
8. Plugin GUI dan land claim yang kompatibel dengan seluruh stack.

## 14. Kriteria Keberhasilan

Rancangan dianggap berhasil ketika:

- Pemain dapat masuk dan memilih mode melalui Lobby.
- Pemain memiliki saldo yang konsisten di semua mode.
- Pemain dapat membuat dan mengelola pulau SkyBlock.
- Owner dapat mengundang pemain yang berada di Lobby.
- Pemain dapat menerima atau menolak undangan dengan aman.
- Anggota tim dapat membangun sesuai permission.
- Upgrade pulau tidak merusak bangunan yang sudah ada.
- Klaim tanah dan shop Survival berfungsi dengan ekonomi.
- Data tetap konsisten setelah restart server.
- Fitur dapat dikembangkan tanpa perlu merombak seluruh arsitektur.
