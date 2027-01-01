# ZedOS

Sistem operasi ringan berbasis Debian 13 yang bekerja langsung dari terminal, untuk laptop, komputer lab, dan
komputer lama.

**[Unduh ZedOS 1.1.0](https://repos.zedlabs.id/zedos/)** (ISO 2,5 GB, amd64, UEFI dan BIOS)

## Periksa keutuhan unduhan

Simpan `ZedOS-1.1.0-amd64.iso` dan `ZedOS-1.1.0-amd64.iso.sha256` di folder yang sama, lalu jalankan:

```sh
sha256sum -c ZedOS-1.1.0-amd64.iso.sha256
```

Di Windows, jalankan `certutil -hashfile ZedOS-1.1.0-amd64.iso SHA256` dan cocokkan hasilnya.

## Persyaratan

- Prosesor Intel atau AMD 64-bit (x86-64). Tidak untuk Raspberry Pi, ARM, atau Mac dengan chip Apple.
- RAM minimal 2 GB, disarankan 4 GB untuk peramban dan aplikasi kantor.
- Disk minimal 16 GB, disarankan 32 GB. Seluruh isi disk tujuan dihapus saat pemasangan.
- Flashdisk minimal 4 GB untuk membuat media pemasangan.
- Secure Boot dimatikan di pengaturan BIOS/UEFI.
- Kartu grafis apa pun. Tanpa GPU yang didukung, tampilan digambar oleh prosesor.
- Internet tidak diperlukan untuk memasang, hanya untuk memperbarui dan menambah aplikasi.

## Tentang ZedOS

ZedOS adalah Debian 13 yang sudah disiapkan untuk bekerja dari terminal. Tidak ada desktop dengan ikon
dan taskbar: setelah masuk, Anda langsung mendapat terminal satu layar penuh. Peramban, pemutar video,
dan aplikasi kantor dibuka dengan mengetik namanya. Karena itu ZedOS ringan, tetapi pengguna perlu
terbiasa mengetik perintah.

## Yang sudah tersedia

- Peramban ZedBrowser dan Chromium, LibreOffice Writer dan Calc, Inkscape, pembaca PDF, serta
  pemutar video dan musik.
- ZedLink untuk layar, cadangan, dan berkas ponsel Android lewat USB.
- Alat pengembangan: Git, GCC dan Clang, Go, Node.js, Python 3, PHP, serta Neovim.
- Basis data PostgreSQL dan Redis, serta asisten kode Codex yang meminta Anda masuk dengan akun sendiri.
- Prompt yang menampilkan pemakaian CPU, GPU, RAM, jaringan, dan baterai.
- Enam layar kerja terpisah (TTY1 sampai TTY6).
- Dukungan pencetak, pemindai, Bluetooth, dan Wi-Fi.

Perangkat lunak yang tidak boleh kami sebarkan ulang tidak disertakan di dalam ISO. Anda dapat
menambahkannya langsung dari penerbitnya setelah ZedOS terpasang:

```sh
zedos-tambah zoom
zedos-tambah transcreen
```

## 1. Tulis ISO ke flashdisk

Semua data di flashdisk akan terhapus.

**Windows:** pakai [Rufus](https://rufus.ie), pilih berkas ISO, lalu pilih mode **DD Image** saat ditanya.

**Linux:** cari nama flashdisk dengan `lsblk`, lalu ganti `sdX` pada perintah berikut. Pastikan
namanya benar, karena isi perangkat itu akan dihapus.

```sh
sudo dd if=ZedOS-1.1.0-amd64.iso of=/dev/sdX bs=4M status=progress conv=fsync
```

## 2. Nyalakan dari flashdisk

1. Colokkan flashdisk, lalu nyalakan komputer sambil menekan tombol menu boot (umumnya F12, F9, F8, atau Esc).
2. Pilih flashdisk tersebut.
3. Di menu ZedOS, pilih baris pertama.
4. Masuk dengan pengguna `live` dan sandi `live`.

Anda bisa mencoba ZedOS sepuasnya di tahap ini. Isi disk komputer tidak berubah sampai Anda
menjalankan pemasangan.

## 3. Pasang ke komputer

**Cadangkan data Anda terlebih dahulu.** Pemasangan menghapus seluruh disk yang dipilih, termasuk
Windows. Pemasangan berdampingan dengan sistem lain belum didukung.

```sh
sudo install
```

Ikuti pertanyaannya: disk tujuan, nama komputer, bahasa, zona waktu, tata letak keyboard, akun dan
sandi, lalu Wi-Fi. Setelah selesai, jalankan `sudo reboot` dan cabut flashdisk.

## Perintah dasar

| Perintah                 | Kegunaan                                        |
| ------------------------ | ----------------------------------------------- |
| `?`                      | Daftar bantuan perintah                         |
| `web`                    | Buka peramban                                   |
| `wlan`                   | Sambungkan Wi-Fi                                |
| `sys`                    | Lihat keadaan sistem                            |
| `files`                  | Jelajahi berkas                                 |
| `buka nama-berkas`       | Buka dokumen, gambar, atau video                |
| `mati`, `ulang`, `tidur` | Matikan, nyalakan ulang, atau tidurkan komputer |

Pindah layar kerja dengan tombol Windows + F1 sampai F6, Windows + panah kiri atau kanan, atau usapan
tiga jari pada touchpad yang mendukung.

## Pembaruan

ZedOS memakai repositori resmi Debian 13 dan repositori ZEDLABS, sehingga pembaruan keamanan datang
langsung dari Debian:

```sh
sudo apt update && sudo apt upgrade
```

## Keterbatasan yang diketahui

- Akun `live` dan sandinya diketahui umum. Jangan memakai sesi percobaan untuk data penting; akun itu
  dihapus saat pemasangan.
- Secure Boot belum diuji, sehingga perlu dimatikan.
- Belum ada pemasangan berdampingan dengan Windows dan belum ada enkripsi disk pada pemasang.
- ZedOS diberikan tanpa jaminan. Uji di satu komputer sebelum memasangnya di banyak komputer.

## Lisensi

ZedOS bukan proyek resmi Debian dan tidak berafiliasi dengan Debian. Setiap paket mengikuti lisensinya
masing-masing, dengan salinan di `/usr/share/doc`. Kode sumber paket Debian tersedia di
[sources.debian.org](https://sources.debian.org) dan [snapshot.debian.org](https://snapshot.debian.org).
