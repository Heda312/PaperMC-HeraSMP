# HeraSMP Minecraft Server

HeraSMP adalah server Minecraft berbasis **Paper**, yaitu server yang kompatibel
dengan plugin Bukkit/Spigot. Server berjalan pada port `25565`, menggunakan
mode permainan Survival, dan dibatasi hingga 20 pemain sesuai konfigurasi saat
ini.

## Persiapan

- Java yang kompatibel dengan versi Minecraft/Paper pada `server.jar`.
- Salinan seluruh file server, termasuk `server.jar`, konfigurasi, dunia, dan
  folder `plugins`.
- RAM yang cukup. Skrip startup saat ini mengalokasikan 4 GB untuk server.

## Menjalankan server

Jalankan perintah dari folder utama server:

- **Windows:** buka atau jalankan `start.bat`.
- **Linux/macOS:** beri izin eksekusi pada `start.sh` (`chmod +x start.sh`),
  lalu jalankan `./start.sh`.
- **Terminal:** jalankan `java -Xms4096M -Xmx4096M -jar server.jar --nogui`.

Tunggu sampai konsol menampilkan bahwa server selesai dimulai. Untuk
mematikannya dengan aman, ketik `stop` di konsol dan tunggu proses penyimpanan
dunia selesai. Jangan menutup paksa server saat sedang berjalan.

Pada pemakaian pertama, tinjau `eula.txt` dan ubah `eula=false` menjadi
`eula=true` hanya jika Anda menyetujui Minecraft EULA. Kemudian jalankan kembali
server.

Pemain di komputer yang sama dapat tersambung ke `localhost:25565`. Pemain di
jaringan lokal dapat menggunakan alamat IP lokal komputer server dan port
`25565`. Agar dapat diakses dari internet, siapkan firewall dan port forwarding
TCP `25565` pada router, lalu bagikan alamat publik server. Jangan membuka port
atau membagikan alamat publik tanpa memahami risiko dan mengamankan server.

## Mengatur `server.properties`

`server.properties` berada di folder utama server. Hentikan server sebelum
mengubah file ini, simpan perubahan, lalu jalankan kembali server agar
konfigurasi diterapkan. Nilai ditulis dalam format `nama-properti=nilai`.

Pengaturan penting yang digunakan saat ini:

| Properti | Nilai saat ini | Keterangan |
| --- | --- | --- |
| `motd` | `A Minecraft Server` | Pesan server yang terlihat di daftar server. |
| `server-port` | `25565` | Port koneksi pemain. Sesuaikan firewall/router jika diubah. |
| `max-players` | `20` | Jumlah pemain maksimum. |
| `gamemode` | `survival` | Mode permainan awal. Contoh: `creative`, `adventure`, atau `spectator`. |
| `difficulty` | `easy` | Kesulitan: `peaceful`, `easy`, `normal`, atau `hard`. |
| `online-mode` | `false` | Autentikasi akun Minecraft. Baca peringatan keamanan di bawah. |
| `white-list` | `false` | Jika `true`, hanya pemain yang masuk whitelist yang dapat bergabung. |
| `enforce-whitelist` | `true` | Menegakkan whitelist saat dimuat ulang. Untuk akses terbatas, aktifkan juga `white-list`. |
| `view-distance` | `10` | Jarak chunk yang dikirim ke pemain; nilai lebih rendah dapat mengurangi beban. |
| `simulation-distance` | `10` | Jarak chunk yang diproses; nilai lebih rendah dapat mengurangi beban. |
| `level-name` | `world` | Nama folder dunia yang digunakan server. |

Untuk mengaktifkan whitelist, ubah `white-list=true`, lalu jalankan server dan
tambahkan pemain dari konsol:

```text
whitelist add NamaPemain
whitelist list
```

Perintah konsol lainnya:

```text
whitelist remove NamaPemain
op NamaPemain
deop NamaPemain
```

Jangan menambahkan `/` di depan perintah saat mengetik di konsol. Pemain dapat
menggunakan `/` di dalam game.

### Penting: `online-mode`

Konfigurasi saat ini menggunakan `online-mode=false`. Dalam mode ini server
tidak memverifikasi identitas akun pemain, sehingga pemain dapat berpotensi
masuk dengan nama pemain lain. Untuk server yang menerima koneksi langsung,
disarankan mengubahnya menjadi `online-mode=true`. Mode offline hanya layak
digunakan pada backend yang berada di belakang proxy tepercaya dengan
forwarding dan pembatasan jaringan yang dikonfigurasi dengan benar. Jangan
membiarkan server mode offline dapat diakses langsung dari internet.

## Menambahkan plugin

Server ini sudah memiliki beberapa plugin:

- **EssentialsX** — perintah dan fitur umum server.
- **PlaceholderAPI** — placeholder yang dapat digunakan oleh plugin lain.
- **TAB** — pengaturan tab list dan nametag.
- **BetterMessages** — pengaturan format/pesan chat.

Untuk menambahkan plugin:

1. Pastikan plugin ditujukan untuk Paper/Bukkit dan kompatibel dengan versi
   Minecraft server.
2. Unduh file `.jar` hanya dari sumber resmi atau tepercaya plugin tersebut.
   Periksa juga dependensi dan petunjuk instalasinya.
3. Matikan server dengan perintah `stop`.
4. Salin file `.jar` ke folder `plugins` di folder utama server.
5. Jalankan server kembali dan periksa konsol untuk memastikan plugin berhasil
   dimuat. Banyak plugin membuat folder konfigurasi sendiri di `plugins`.
6. Jika mengubah konfigurasi plugin, ikuti dokumentasi plugin tersebut;
   umumnya server perlu dimulai ulang agar perubahan diterapkan.

Jangan menghapus atau mengganti file plugin saat server sedang berjalan.
Hindari perintah `/reload`, karena plugin tertentu dapat mengalami masalah;
gunakan penghentian dan startup ulang server. Buat cadangan dunia dan
konfigurasi sebelum memasang plugin baru atau memperbarui versi plugin.
