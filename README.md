# Duel Buta Warna 🧠

![Thumbnail Duel Buta Warna](thumbnail-duel-buta-warna.png)

Game Roblox adu cepat menebak angka, huruf, dan gambar di balik titik-titik warna. Bisa solo (60 detik), duel 1 vs 1 (duluan benar 3 kali), atau duel melawan robot.

Hanya untuk hiburan, bukan tes medis.

## Fitur

- **Tantangan harian:** 10 soal yang sama untuk semua pemain, sekali coba per hari (berganti pukul 00.00 WIB)
- **3 jenis soal:** angka, huruf, dan gambar
- **3 pulau dengan 18 kursi:** Plaza Utama, Taman Solo, dan Pulau Duel
- **4 tingkat kesulitan**, dengan pilihan warna Merah-Hijau atau Biru-Kuning
- **Lawan robot** yang kecepatannya menyesuaikan hasil pemain
- **Combo solo:** bonus IQ dan tambahan waktu untuk jawaban benar beruntun
- **Rekor pribadi, 7 pangkat, dan 3 misi harian** (berganti pukul 00.00 WIB)

## Cara membuka

Buka `DuelButaWarna.rbxlx` di Roblox Studio, tekan **Play**, lalu duduk di meja bertanda **SOLO** atau **DUEL 1 vs 1**. Tantangan harian dibuka dari tombol oranye di kiri atas.

## Isi skrip

| Lokasi | Skrip | Fungsi |
|---|---|---|
| ReplicatedStorage/Shared | `Config` | Durasi, IQ, tingkat kesulitan, jenis soal, tantangan harian, combo, robot, dan warna |
| ReplicatedStorage/Shared | `Kemajuan` | Daftar pangkat dan misi harian |
| ServerScriptService | `GameServer` | Menghubungkan kursi, pemain, dan permainan |
| ServerScriptService | `Sesi` | Aturan solo, duel, combo, dan robot |
| ServerScriptService | `Harian` | Soal dan aturan tantangan harian |
| ServerScriptService | `Pelat` | Pembuat pelat titik warna: angka, huruf, dan gambar |
| ServerScriptService | `Data` | Menyimpan IQ, kemenangan, rekor, misi, dan hasil harian |
| ServerScriptService | `Lencana` | Nama pangkat di atas kepala dan jejak warna |
| StarterPlayerScripts | `GameClient` | Panel permainan dan tombol |
| StarterPlayerScripts | `Kemajuanku` | Batang pangkat, daftar misi, dan pemberitahuan |
| StarterPlayerScripts | `Harianku` | Tombol dan layar hasil tantangan harian |
| StarterPlayerScripts | `Suara`, `Efek` | Suara dan efek menang |

## Setelah publish

- Atur maksimal 18 pemain per server, sesuai jumlah kursi.
- Data pemain baru tersimpan permanen setelah game dipublish ke Roblox.
- Untuk papan peringkat Friends dan Global, daftarkan ordered data store `JuaraIQ` di Creator Hub.
