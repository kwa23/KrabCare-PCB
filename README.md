# KrabCare PCB

Desain PCB **node master** untuk **KrabCare**, sistem monitoring kualitas air pada budidaya kepiting bakau (*Scylla* spp.) sistem vertikal (apartemen) berbasis *Internet of Things*.

Repositori ini dibuat sebagai bagian dari Tugas Akhir S1 Teknik Komputer, Fakultas Teknik Elektro, Universitas Telkom: **"Pengembangan Sistem Monitoring Kualitas Air pada Budidaya Kepiting Sistem Vertikal"**. Sistem ditujukan bagi mitra, Supermarket Kepiting Surabaya.

> Repositori ini hanya memuat desain **perangkat keras (PCB)**. Kode edge (Raspberry Pi), backend, dashboard web, dan aplikasi mobile berada di repositori terpisah: [mohamadfaisalbashir/krabcare](https://github.com/mohamadfaisalbashir/krabcare).

---

## Latar belakang singkat

Kepiting bakau sangat sensitif terhadap perubahan kualitas air. Fluktuasi pH, suhu, dan salinitas yang tidak terpantau menjadi salah satu penyebab tingginya angka kematian selama masa pemeliharaan. Pemantauan manual tidak mampu mendeteksi perubahan mendadak, apalagi pada budidaya komersial yang memiliki banyak kolam.

KrabCare memantau tiga parameter secara otomatis dan periodik, lalu mengolahnya di sisi *edge* menjadi status kualitas air (Aman, Waspada, Bahaya) dan prediksi jangka pendek. Hasilnya dapat dipantau pembudidaya melalui dashboard web dan aplikasi mobile, termasuk *push notification*.

## Fungsi PCB ini

PCB ini adalah papan induk untuk **node master/slave**, yaitu ESP32 yang:

1. membaca sensor di kolamnya sendiri (suhu, pH, salinitas),
2. menampilkan hasil pembacaan pada LCD 20x4,
3. mengirim data ke Raspberry Pi 5 melalui UART dalam format satu baris JSON per paket (pada node master saja).

Raspberry Pi 5 kemudian menjalankan klasifikasi *fuzzy* Mamdani, prediksi *Weighted Linear Regression* (15, 30, dan 60 menit), serta estimasi fraksi amonia (NH3), lalu meneruskan hasilnya ke *cloud* melalui jaringan seluler.

PCB menyatukan seluruh sambungan sehingga ESP32 dan modul-modul pendukung dapat dilepas dan dipasang tanpa membongkar kabel, dan pemeriksaan kerusakan menjadi lebih mudah.

```
Sensor (pH, suhu, salinitas)
        |
   [ PCB node master: ESP32 + ADS1115 ]  -- LCD 20x4
        |  UART 115200 8N1
   Raspberry Pi 5  (fuzzy, WLR, NH3)
        |  GSM (SIM7600G)
     Backend  ->  Dashboard web / Aplikasi mobile
```

Node *slave* (kolam lain) menggunakan papan terpisah berupa PCB bolong dan mengirim data ke node master melalui ESP-NOW. Papan tersebut tidak termasuk dalam repositori ini.

## Komponen pada PCB

| Komponen | Peran |
|---|---|
| ESP32 DevKitC V4 (32D) | Mikrokontroler node master |
| ADS1115 (ADC 16-bit, I2C) | Membaca sinyal analog sensor pH (A0) dan salinitas/EC (A1) |
| Level shifter dua arah BSS138 | Penghubung logika I2C 3,3 V (ESP32) dan 5 V (ADS1115, LCD) |
| Modul buck MP1584 (keluaran tetap 5 V) | Menurunkan 12 V dari adaptor menjadi 5 V untuk seluruh papan |
| Barrel jack 12 V DC | Masukan daya (adaptor 12 V 2 A) |
| Header DS18B20 + resistor *pull-up* 4,7 kΩ | Sensor suhu, data pada GPIO33 |
| Header LCD I2C 4 pin | LCD 20x4 dengan *backpack* I2C |
| Terminal blok 3 pin (UART) | TX2 (GPIO17), RX2 (GPIO16), dan GND menuju Raspberry Pi 5 |
| 4 lubang baut M3 | Pemasangan papan pada dudukan casing |

Sensor yang dipakai pada node master:

- **pH**: DFRobot Gravity Analog pH Meter Pro V2 (SEN0169-V2)
- **Suhu**: DS18B20 *waterproof*
- **Salinitas**: DFRobot Gravity Analog Electrical Conductivity Sensor K=10 (DFR0300-H)

Ukuran papan sekitar 96,8 x 89,2 mm.

## Versi dan Tampilan PCB

| Versi | Status | Catatan |
|---|---|---|
| [v2.3.0](KrabCareMS%20v2.3.0) | Tidak dirakit | Desain ulang setelah masalah pada jalur I2C dan pembacaan pH |
| [v2.3.1](KrabCareMS%20v2.3.1) | **Dirakit dan terverifikasi** | Jalur I2C ADS1115 dan LCD dicabangkan dari satu pasang kanal level shifter (LV/HV 1 dan 2) |

### v2.3.1 (Dirakit dan terverifikasi)

| Tampak Depan | Tampak Belakang |
| :---: | :---: |
| ![KrabCareMS v2.3.1 Depan](assets/v2.3.1-front.png) | ![KrabCareMS v2.3.1 Belakang](assets/v2.3.1-back.png) |

### v2.3.0 (Tidak dirakit)

| Tampak Depan | Tampak Belakang |
| :---: | :---: |
| ![KrabCareMS v2.3.0 Depan](assets/v2.3.0-front.png) | ![KrabCareMS v2.3.0 Belakang](assets/v2.3.0-back.png) |

### Masalah yang melatarbelakangi v2.3.x

Pada versi sebelumnya (v2.2.x), jalur I2C menuju LCD dikeluarkan melalui kanal HV3 (SDA) dan HV4 (SCL) modul BSS138, terpisah dari jalur I2C sensor. Dua masalah muncul:

- jalur I2C ke LCD tidak berfungsi dengan baik,
- pembacaan pH sangat tidak stabil (air minum terbaca sekitar pH 12).

### Perbaikan pada v2.3.1

Hanya kanal LV/HV 1 dan 2 yang dipakai. Jalur SDA dan SCL dicabangkan dari kanal tersebut sekaligus ke ADS1115 (sensor) dan ke LCD. Setelah perakitan, jalur I2C berfungsi dan pembacaan pH kembali normal.

<!-- TODO: tuliskan perbedaan konkret v2.3.0 terhadap v2.3.1 (misalnya cara pencabangan atau penataan jalur) -->

## Struktur repositori

```
KrabCare-PCB/
├── assets/
│   ├── v2.3.0-front.png
│   ├── v2.3.0-back.png
│   ├── v2.3.1-front.png
│   └── v2.3.1-back.png
├── KrabCareMS v2.3.0/
│   ├── KrabCareMS.kicad_pro
│   ├── KrabCareMS.kicad_sch
│   ├── KrabCareMS.kicad_pcb
│   ├── fp-lib-table
│   └── gerber/          (Gerber dan berkas drill)
├── KrabCareMS v2.3.1/   (struktur sama)
├── .gitignore
└── README.md
```

## Membuka dan memproduksi

- Dibuat dengan **KiCad 10.0**. Versi KiCad yang lebih lama mungkin tidak dapat membuka berkas ini.
- Footprint kustom (modul MP1584 dan ESP32 DevKitC) dirujuk melalui `fp-lib-table`. Pastikan library kustom tersedia pada path yang tertera.
- Untuk pembuatan papan, gunakan berkas pada folder `gerber/` pada versi yang diinginkan. Ekspor ulang dari berkas `.kicad_pcb` apabila desain diubah.

## Catatan pengoperasian

- Keluaran MP1584 harus **5 V** sebelum ESP32, ADS1115, LCD, dan sensor disambungkan. Ukur dengan multimeter.
- Jalur UART menuju Raspberry Pi 5: TX disilang ke RX, GND wajib disatukan, parameter 115200 baud 8N1.
- Sensor pH dan salinitas perlu dikalibrasi sebelum dipakai (pH tiga titik: 4,01; 6,86; 9,18; salinitas satu titik: 12,88 mS/cm). Konstanta hasil kalibrasi disalin ke *firmware*.
- Casing yang dipakai berperingkat IP66, lebih rendah dari target IP67 pada rancangan awal.

## Tim

Tugas Akhir S1 Teknik Komputer, Fakultas Teknik Elektro, Universitas Telkom.

- Nathanael Liongky Pratama
- Mohamad Faisal Bashir
- Prasta Arya Seta

Pembimbing: Dr. Purba Daru Kusuma, S.T., M.T. dan Faisal Candrasyah Hasibuan, S.T., M.T.

Mitra: Supermarket Kepiting Surabaya.

## Lisensi

<!-- Pilih lisensi, misalnya CERN-OHL-P-2.0 untuk perangkat keras terbuka, atau tulis "Hak cipta dilindungi" jika tidak dibuka untuk umum. -->