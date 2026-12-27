# Duel Buta Warna 🧠

Game Roblox adu cepat menebak angka di balik titik-titik warna. Bisa solo (60 detik) atau duel 1 vs 1 (duluan benar 3 kali).

Hanya untuk hiburan, bukan tes medis.

## Cara membuka

Buka `DuelButaWarna.rbxlx` di Roblox Studio, tekan **Play**, lalu duduk di kursi biru (solo) atau merah (duel).

## Isi skrip

| Lokasi | Skrip | Fungsi |
|---|---|---|
| ReplicatedStorage/Shared | `Config` | Durasi, IQ, tingkat kesulitan, dan warna |
| ServerScriptService | `GameServer` | Menghubungkan kursi, pemain, dan permainan |
| ServerScriptService | `Sesi` | Aturan solo dan duel |
| ServerScriptService | `Pelat` | Pembuat pelat titik warna |
| ServerScriptService | `Data` | Menyimpan IQ dan kemenangan |
| StarterPlayerScripts | `GameClient`, `Suara`, `Efek` | Tampilan, suara, dan efek menang |

IQ dan kemenangan baru tersimpan permanen setelah game dipublish ke Roblox.
