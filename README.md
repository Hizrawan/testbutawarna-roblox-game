# Duel Buta Warna 🧠

![Thumbnail Duel Buta Warna](thumbnail-duel-buta-warna.png)

Game Roblox adu cepat menebak angka di balik titik-titik warna. Bisa solo (60 detik), duel 1 vs 1 (duluan benar 3 kali), atau duel melawan robot.

Hanya untuk hiburan, bukan tes medis.

## Fitur

- **4 tingkat kesulitan**, dengan pilihan warna Merah-Hijau atau Biru-Kuning
- **Lawan robot** yang kecepatannya menyesuaikan hasil pemain
- **Combo solo:** bonus IQ dan tambahan waktu untuk jawaban benar beruntun
- **Rekor pribadi, 7 pangkat, dan 3 misi harian** (berganti pukul 00.00 WIB)

## Cara membuka

Buka `DuelButaWarna.rbxlx` di Roblox Studio, tekan **Play**, lalu duduk di kursi biru (solo) atau merah (duel).

## Isi skrip

| Lokasi | Skrip | Fungsi |
|---|---|---|
| ReplicatedStorage/Shared | `Config` | Durasi, IQ, tingkat kesulitan, combo, robot, dan warna |
| ReplicatedStorage/Shared | `Kemajuan` | Daftar pangkat dan misi harian |
| ServerScriptService | `GameServer` | Menghubungkan kursi, pemain, dan permainan |
| ServerScriptService | `Sesi` | Aturan solo, duel, combo, dan robot |
| ServerScriptService | `Pelat` | Pembuat pelat titik warna |
| ServerScriptService | `Data` | Menyimpan IQ, kemenangan, rekor, dan misi |
| ServerScriptService | `Lencana` | Nama pangkat di atas kepala dan jejak warna |
| StarterPlayerScripts | `GameClient` | Panel permainan dan tombol |
| StarterPlayerScripts | `Kemajuanku` | Batang pangkat, daftar misi, dan pemberitahuan |
| StarterPlayerScripts | `Suara`, `Efek` | Suara dan efek menang |

## Setelah publish

- Data pemain baru tersimpan permanen setelah game dipublish ke Roblox.
- Untuk papan peringkat Friends dan Global, daftarkan ordered data store `JuaraIQ` di Creator Hub.
