# Hackintosh EFI



Repository ini merupakan dokumentasi Hackintosh penulis yang telah mencoba berulang kali
Berisi konfigurasi OpenCore EFI untuk **[Thinkpad L390 Yoga]** yang menjalankan macOS **[MacOs 15 Sequoia]**.

> **⚠️ DISCLAIMER:**
> Gunakan EFI ini dengan risiko Anda sendiri (DO NOT USE WITHOUT BACKUP). Penulis tidak bertanggung jawab atas kerusakan data atau hardware yang mungkin terjadi. Selalu siapkan installer USB cadangan.

## 💻 Spesifikasi Hardware
| Komponen | Detail |
| :--- | :--- |
| **Model** | [Lenovo ThinkPad L390 Yoga] |
| **CPU** | [Intel Core i5-8365U] |
| **iGPU** | [Intel UHD 620] |
| **RAM** | [16GB DDR4] |
| **Storage** | [NVMe SSD Toshiba] |
| **Audio** | [ALC256] |
| **Wi-Fi/BT** | [Intel Wireless AC-9560] |
| **Bootloader** | OpenCore [Versi, misal: 1.0.6] |

## ✅ Status (Working/Not Working)
* [x] Graphics Acceleration (QE/CI)
* [x] Audio (Speaker & Mic)
* [x] Bluetooth
* [x] Wi-Fi gajalan secara native jadi pake itlwn dan harus install helioport di mac nya biar bisa internetan
* [x] Battery Indicator
* [x] Touchpad/Trackpad gestures tapi kadang error, hoki"an lah
* [x] Sleep/Wake masih suka error, pokoknya jangan biarin ditinggal lama
* [ ] untuk icloud dan fitur" khusus lainnya gabisa dipake kecuali mau ganti modul wifinya

---

## 🛠️ Cara Menggunakan EFI Ini (Tutorial Setup config.plist)

Catatan: untuk macOs Sequoia penulis tidak berhasil terhubung ke menggunakan Airportlwn.kexts jadi, disarankan untuk mengganti/menonaktifkan kexts tersebut ke itlwn.kexts dan menginstall helioport setelah berhasil booting ke Mac nya.  

EFI ini **belum memiliki Serial Number (SMBIOS)** yang valid untuk alasan privasi dan keamanan. Anda **WAJIB** membuat SMBIOS sendiri agar iServices (iCloud, iMessage, FaceTime) berfungsi.
Ikuti langkah berikut sebelum melakukan booting


### 1. Persiapan Tools
Pastikan Anda memiliki tools berikut (tersedia untuk Windows, Linux, & macOS):
* **[GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)** - Untuk buat serial number.
* **[ProperTree](https://github.com/corpnewt/ProperTree)** - Untuk mengedit file .plist.

### 2. Generate SMBIOS Baru
1. Download repository ini (ZIP) atau `git clone`.
2. Buka folder `EFI/OC`.
3. Jalankan **GenSMBIOS**.
   * Pilih opsi `1` untuk install/update macserial.
   * Pilih opsi `3` untuk Generate SMBIOS.
   * Ketikkan model SMBIOS yang sesuai dengan hardware ini: **[Tulis Model SMBIOS, misal: MacBookPro15,2]**.
   * Copy output yang muncul (Type, Serial, Board Serial, SmUUID).

### 3. Edit config.plist
1. Jalankan **ProperTree** dan buka file `config.plist` yang ada di dalam folder `EFI/OC` tapi kalau gaada buat aja 'config.plist'.
2. Navigasi ke bagian: `PlatformInfo` -> `Generic`.
3. Masukkan data dari GenSMBIOS ke kolom yang sesuai:
   * **SystemProductName** -> Isi dengan `Type` (misal: MacBookPro15,2)
   * **SystemSerialNumber** -> Isi dengan `Serial`
   * **MLB** -> Isi dengan `Board Serial`
   * **SystemUUID** -> Isi dengan `SmUUID`
4. Pastikan `ROM` terisi (bisa gunakan MAC Address ethernet atau biarkan default jika sudah ada).

### 4. Simpan & Booting
1. Tekan `Ctrl + S` (atau `Cmd + S`) untuk menyimpan perubahan pada `config.plist`.
2. Salin folder **EFI** yang sudah diedit ke partisi EFI di USB Installer atau Hardisk Anda.
3. Restart dan boot melalui OpenCore.

---

##  credits
* [Acidanthera](https://github.com/acidanthera) untuk OpenCore dan Kexts.
* [Dortania](https://dortania.github.io/) untuk panduan dari awalnya
