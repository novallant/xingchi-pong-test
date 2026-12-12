# Rancangan konseptual motherboard Intel Core i3-1215U

**KONSEPTUAL — BELUM SIAP FABRIKASI**  
Dokumen: MB-I31215U-CONCEPT • revisi 0.1 • 12 Desember 2026  
Permintaan: `task-chat.md`. Seluruh rujukan lembar S01–S16 mengacu pada spesifikasi di dokumen ini, bukan berkas skematik EDA.

## A. Audit awal, platform dan batas rancangan

Audit lokal menemukan instruksi tugas dan hasil run sebelumnya; tidak ditemukan berkas datasheet platform, pinout, panduan layout, spesifikasi VR, reference schematic, atau firmware motherboard. Tidak ada sumber teknis eksternal yang diunduh atau dibaca pada run ini. Tidak ada permintaan API. Identitas produk pada judul berasal dari permintaan, bukan verifikasi silang dokumen Intel.

| Parameter identitas | Hasil audit |
|---|---|
| Produk yang diminta | Intel Core i3-1215U, disebut Alder Lake-U di brief |
| Mobile/BGA | Persyaratan brief; belum diverifikasi terhadap datasheet pada run ini |
| Kode paket resmi, jumlah bola, dimensi | BELUM TERVERIFIKASI; harus cocok dengan ordering code dan datasheet |
| Varian die, stepping, ordering code/S-Spec | BELUM TERVERIFIKASI |
| Model dan revisi motherboard | Belum ditentukan |
| Pinout, ball map, NC/reserved | Tidak tersedia; simbol/footprint CPU tidak dibuat |
| Fungsi terintegrasi dalam paket dan IC eksternal | Pembagian tepat belum terverifikasi; tidak menambahkan PCH desktop |

Ini adalah rancangan motherboard di sekitar prosesor. Rangkaian transistor internal die tidak direkonstruksi. Angka spesifikasi produk, bila nanti tersedia, tidak menggantikan ball map atau panduan desain platform.

Pertanyaan platform yang masih perlu dijawab: model/revisi motherboard; foto marking atau kode CPU tanpa data rahasia; dokumen platform yang boleh digunakan; spesifikasi adaptor dan baterai; tipe/kapasitas/organisasi RAM; SSD; panel; port; EC; firmware berlisensi yang sesuai; batas ukuran PCB; target daya/pendinginan; dan EDA beserta versinya. Jawaban ini tidak menghalangi penyusunan konsep berikut.

**Asumsi kerja untuk membatasi konsep, bukan fakta dukungan hardware:** papan baru tanpa target model komersial; input adaptor DC dengan rating belum ditentukan; baterai tidak termasuk konfigurasi awal; satu teknologi memori DDR4 dengan target kapasitas total 16 GB dan bentuk fisik belum dipilih; satu SSD NVMe M.2; satu panel eDP; satu port USB-A dengan generasi belum dipilih; tombol power, EC dan kipas. USB-C/PD, SATA, HDMI, audio, dan jaringan adalah opsi yang belum diaktifkan. Semua pilihan harus ditinjau ulang terhadap dukungan SKU. Tidak ada target jumlah layer, ukuran papan, atau nilai rail yang diasumsikan.

## B. Register sumber dan data yang dibutuhkan

“Belum diperiksa” berarti judul/jenis sumber merupakan target pencarian, bukan kutipan yang membuktikan desain. Nomor revisi, halaman, dan tabel yang tidak tersedia sengaja tidak diisi dengan perkiraan.

| ID | Sumber / lokasi | Revisi, halaman/tabel | Cakupan dan status |
|---|---|---|---|
| SRC-00 | `task-chat.md`, berkas lokal | Tidak mencantumkan revisi/halaman | Dibaca; spesifikasi permintaan saja, bukan dokumen hardware |
| SRC-01 | Entri resmi Intel Core i3-1215U di Intel Product Specifications; portal https://www.intel.com/content/www/us/en/ark.html | BELUM TERVERIFIKASI | Perlu entri produk tepat untuk paket, memori, I/O, batas daya; portal belum diakses |
| SRC-02 | Datasheet Intel untuk platform/varian yang sesuai; portal https://www.intel.com/content/www/us/en/resources-documentation/developer.html | Judul tepat, nomor dokumen, revisi, halaman/tabel belum tersedia | Wajib untuk ball map, domain daya, electrical limits, NC/reserved; belum diperiksa |
| SRC-03 | Platform Design Guide dan reference schematic yang cocok dengan SKU/stepping | Berkas, revisi dan halaman belum tersedia | Wajib untuk topologi, sequencing, strap, clock/reset, SI/PI dan layout |
| SRC-04 | Spesifikasi antarmuka VR yang diwajibkan platform serta datasheet controller pilihan | Belum tersedia | Wajib untuk kontrol VR, load line, telemetry, arus dan fault |
| SRC-05 | Datasheet DRAM/modul serta standar memori yang dipilih | Belum tersedia | Organisasi RAM, pinout, VREF, terminasi dan aturan routing |
| SRC-06 | Datasheet regulator, EC, flash, proteksi, konektor dan kipas yang akhirnya dipilih | Belum ada pemilihan | Rating, pin, rangkaian aplikasi, firmware dan batas operasi |
| SRC-07 | Spesifikasi PCIe/M.2, USB dan panel/eDP sesuai revisi yang digunakan | Belum tersedia | Konektor, sideband, daya, coupling, sinyal dan sequencing |

SRC-01 sampai SRC-04 ditargetkan dari Intel atau jalur distribusi resmi yang berhak digunakan; SRC-05 sampai SRC-07 dari penerbit standar dan produsen terkait. Belum ada sumber pihak ketiga yang digunakan. Nama keluarga platform saja tidak cukup untuk menentukan dokumen yang cocok. Dokumen yang aksesnya dibatasi harus disediakan melalui akses yang sah; tidak diasumsikan tersedia publik.

## C. Diagram sistem dan pohon daya

Semua panah berikut menunjukkan **hubungan fungsi yang diusulkan**, bukan net, pin, lane atau koneksi listrik yang telah diverifikasi.

```text
Adaptor DC
   │
   ▼
Proteksi input → power path → bus input terlindungi
                               ├─ regulator awal → domain siaga [TBD] → EC
                               ├─ VR prosesor → domain CPU [TBD]
                               ├─ regulator memori → domain RAM [TBD]
                               └─ regulator beban → SSD / panel / USB / kipas [TBD]

                    ┌────────────────────────────┐
RAM DDR4 [usulan] ↔  │ Paket i3-1215U              │ ↔ NVMe [usulan]
Flash [TBD]      ↔  │ ball map dan fungsi belum   │ ↔ USB-A [usulan]
EC [TBD]         ↔  │ diverifikasi                │ → eDP [usulan]
Clock/reset [TBD] → └────────────────────────────┘
Tombol/lid/sensor → EC → kontrol daya/kipas [hubungan belum diverifikasi]
```

Tidak ada klaim bahwa rail dapat digabung, bahwa semua domain mempunyai tegangan sama, atau bahwa urutan cabang pada gambar adalah urutan penyalaan. Konverter tambahan ditentukan setelah rentang input/output, beban dan sequencing diperoleh. Baterai memerlukan revisi power path dan charger tersendiri jika dimasukkan kemudian.

## D. Spesifikasi lembar dan tabel koneksi

Setiap lembar berstatus revisi 0.1 konseptual. Refdes berikut dialokasikan agar unik; belum mewakili simbol, footprint, nilai atau komponen yang dipilih. U1 hanya muncul sebagai referensi lintas lembar, tanpa nomor bola. Semua calon net berawalan `C_` adalah label konsep, bukan net resmi Intel. Dalam EDA kelak, U1 harus dibagi menjadi unit power/ground, memori, I/O, display dan kontrol dengan seluruh ball number dari sumber yang sama; NC/reserved mengikuti instruksi sumber.

| Lembar | Judul dan fungsi | Refdes yang dialokasikan | Detail yang harus ditentukan sebelum digambar | Sumber wajib / lintas lembar |
|---|---|---|---|---|
| S01 | Sistem dan pohon daya | U1 CPU | Identitas paket, fungsi terintegrasi, jumlah interface dan alokasi I/O; PCH eksternal tidak diasumsikan | SRC-01/02/03; S02–S16 |
| S02 | Input adaptor dan power path | J201 input, F201 sekering, D201 proteksi surge, Q201/Q202 sakelar input, U201 kontrol power path, R201 sense | Polaritas konektor, rentang input, surge, ESD, reverse polarity, inrush, SOA MOSFET, arus sekering dan sense Kelvin; charger hanya setelah baterai ditentukan | SRC-03/06; S03/S05 |
| S03 | Daya prosesor | U301 controller VR, U302 tahap daya, L301 induktor, R301 sense, C301 bulk | Daftar domain, rentang tegangan, arus kontinu/transien, fase, FET/DrMOS, feedback, kompensasi, remote sense, enable/PG dan protokol kontrol; jumlah tahap masih TBD | SRC-02/03/04/06; S04/S05/S15 |
| S04 | Decoupling dan PDN | C401 kapasitor lokal, C402 bulk | Matriks kapasitor per domain: nilai, jumlah, rating, toleransi, DC bias, ESR/ESL, jarak/return vias dan mounting inductance; membutuhkan simulasi PDN | SRC-02/03/06; S03/S07/S16 |
| S05 | Sequencing, standby dan fault | U501 supervisor bila diperlukan | Domain always-on/standby/run, enable, PG, sleep dan reset resmi; ambang, delay, timeout, discharge dan fault latch; jangan menetapkan nama sinyal CPU dari dugaan | SRC-02/03/04; S02/S03/S06/S09 |
| S06 | Clock dan reset | U601 sumber/buffer clock bila diperlukan | Tentukan sumber internal/eksternal, frekuensi, level, jitter, distribusi, terminasi, pull dan reset tiap peripheral; kristal tidak ditambahkan tanpa dasar | SRC-02/03/06/07; S05/S10/S15 |
| S07 | Memori DDR4 usulan | U701 DRAM atau J701 soket, alternatif belum dipilih | Pilih salah satu bentuk fisik, kanal/rank/lebar, DQ/DQS, alamat/perintah/clock, suplai, VREF, ODT/terminasi, SPD bila sesuai, routing dan training; DDR5/LPDDR tidak dicampurkan | SRC-01/02/03/05; S03/S04/S06 |
| S08 | Boot dan firmware | U801 flash, J801 programming bila didukung | Verifikasi jenis bus dan pin flash, kapasitas, tegangan, strap boot, write protect, isolasi programmer dan urutan suplai; image harus sesuai motherboard dan silikon | SRC-02/03/06; S05/S09 |
| S09 | EC dan manajemen daya | U901 EC, SW901 tombol, J901 keyboard/lid bila perlu | Pilih EC dan firmware, hubungan EC-platform, pull, level shifting bila perlu, power button, lid, keyboard, kontrol enable/PG dan sensor; bus belum dipastikan | SRC-02/03/06; S05/S08/S14 |
| S10 | Penyimpanan NVMe | J1001 M.2 | Key, panjang modul, lane dan arah TX/RX, clock, reset, sideband, suplai, inrush, deteksi dan lokasi kapasitor coupling mengikuti spesifikasi; SATA belum dimasukkan | SRC-01/02/03/07; S03/S06 |
| S11 | USB-A | J1101 port, U1101 load switch, D1101 ESD | Pilih generasi/jumlah pasangan, host mapping, VBUS, pembatas arus, overcurrent, return dan ESD; coupling hanya jika diwajibkan spesifikasi; USB-C memerlukan studi CC/PD/mux terpisah | SRC-01/02/03/06/07; S02/S05 |
| S12 | Display eDP | J1201 panel, U1201 driver backlight bila perlu, D1201 ESD | Cocokkan panel, lane, AUX, HPD jika digunakan, daya panel/backlight, kontrol dimming dan power sequence; DDC hanya untuk opsi antarmuka yang memerlukannya | SRC-01/02/03/06/07; S05/S06 |
| S13 | Opsi audio dan jaringan | Belum dialokasikan | Tidak dipasang pada konsep dasar; bila dibutuhkan, verifikasi bus codec/amplifier, konektor dan modul Wi-Fi/BT/Ethernet, suplai, clock, antena dan kompatibilitas sebelum memilih part | SRC-01/02/03/06; S01/S03 |
| S14 | Thermal dan kipas | J1401 kipas, U1401 sensor bila perlu | Pinout kipas, level PWM/tach, pull-up, proteksi, kurva kontrol, sensor dan proteksi panas; heatsink berdasarkan batas daya dan lingkungan terverifikasi | SRC-01/02/03/06; S09/S16 |
| S15 | Debug dan pengujian | TP1501 input, TP1502 rail uji, J1501 debug bila didukung | Tentukan titik ukur tiap rail, enable/PG/reset, clock melalui metode probing yang disetujui; debug sesuai dokumentasi, tanpa stub uji sembarang pada pasangan cepat | SRC-02/03/06; S03/S05/S06 |
| S16 | Ground, shield, mounting dan EMI | H1601 mounting, SH1601 shield bila diperlukan | Return path, kontak chassis, ESD return, ground konektor, clearance mounting, footprint mekanik dan integritas plane; jangan memecah ground berdasarkan dugaan | SRC-03/06/07; seluruh lembar |

### Tabel rencana koneksi — bukan wiring/netlist yang disetujui

Tidak ada koneksi pin-ke-pin yang dapat dinyatakan tervalidasi dari bukti yang tersedia. `TBD` bukan nama pin dan **tidak boleh** menjadi pin buatan dalam simbol. Arah di bawah adalah maksud fungsi konseptual. Semua domain, endpoint fisik dan komponen pendukung masih perlu ditentukan.

| Komponen.pin/bola | Calon net | Tujuan.pin | Arah/jenis | Domain tegangan | Pendukung | Sumber | Status |
|---|---|---|---|---|---|---|---|
| J201.TBD | C_INPUT | F201.TBD → Q201.TBD | Daya masuk | TBD | Proteksi D201, U201 dan sense R201; detail TBD | SRC-03/06 belum tersedia | BELUM TERVERIFIKASI |
| U201.TBD | C_INPUT_PROTECTED | U301.TBD | Daya | TBD | Bulk/input filter TBD | SRC-03/04/06 belum tersedia | BELUM TERVERIFIKASI |
| U301.TBD | C_CPU_DOMAIN_TBD | U1.bola-TBD | Daya | TBD per domain | U302/L301/C301; sense/feedback TBD | SRC-02/03/04 belum tersedia | BELUM TERVERIFIKASI |
| C401.TBD | C_CPU_DOMAIN_TBD | U1.bola-TBD | Decoupling | TBD | Return ground dan vias TBD | SRC-02/03 belum tersedia | BELUM TERVERIFIKASI |
| U1.bola-TBD | C_MEM_GROUP | U701.TBD atau J701.TBD | Kelompok data/kontrol, arah per sinyal TBD | TBD | Terminasi/VREF/SPD sesuai topologi | SRC-02/03/05 belum tersedia | BELUM TERVERIFIKASI |
| U1.bola-TBD | C_BOOT_GROUP | U801.TBD | Bus boot, arah TBD | TBD | Pull/strap/proteksi tulis TBD | SRC-02/03/06 belum tersedia | BELUM TERVERIFIKASI |
| U901.TBD | C_POWER_CONTROL | U1.bola-TBD / U501.TBD | Kontrol, arah per sinyal TBD | TBD | Pull/level shift TBD | SRC-02/03/06 belum tersedia | BELUM TERVERIFIKASI |
| U601.TBD | C_CLOCK_GROUP | U1.bola-TBD / J1001.TBD | Clock usulan; topologi TBD | TBD | Terminasi/buffer TBD | SRC-02/03/07 belum tersedia | BELUM TERVERIFIKASI |
| U1.bola-TBD | C_STORAGE_GROUP | J1001.TBD | Data diferensial, dua arah melalui pasangan terpisah | TBD | Coupling/reset/clock TBD | SRC-02/03/07 belum tersedia | BELUM TERVERIFIKASI |
| U1.bola-TBD | C_USB_GROUP | J1101.TBD | Data USB; generasi TBD | TBD | D1101, U1101 dan jalur daya terpisah | SRC-02/03/07 belum tersedia | BELUM TERVERIFIKASI |
| U1.bola-TBD | C_DISPLAY_GROUP | J1201.TBD | Video keluar dan kontrol TBD | TBD | ESD/daya panel/backlight TBD | SRC-02/03/07 belum tersedia | BELUM TERVERIFIKASI |
| U901.TBD | C_FAN_CONTROL | J1401.TBD | PWM keluar/tach masuk bila sesuai kipas | TBD | Pull/driver/proteksi TBD | SRC-03/06 belum tersedia | BELUM TERVERIFIKASI |

Kelak gunakan label net resmi, junction eksplisit, ground/power flag yang benar, polaritas kapasitor/dioda, serta orientasi MOSFET dari datasheet. Kawat bersilangan tanpa koneksi tidak diberi junction. Jangan mengekspor tabel kandidat ini sebagai netlist.

## E. BOM awal — daftar fungsi, bukan daftar belanja

Jumlah di sini adalah jumlah posisi referensi yang dialokasikan; kebutuhan fisik akhir, khususnya fase VR dan kapasitor, belum diketahui. Semua MPN, paket, nilai/rating dan datasheet komponen **BELUM TERVERIFIKASI**; tidak ada rekomendasi substitusi berdasarkan fungsi saja.

| Refdes | Jumlah posisi | Fungsi | MPN / paket / nilai-rating | Sumber pemilihan | Status |
|---|---|---|---|---|---|
| U1 | 1 | Prosesor target i3-1215U | Ordering code, paket dan ball map TBD | SRC-01/02 | Target produk; varian belum dipilih |
| J201, F201, D201 | Masing-masing 1 | Input, sekering, surge | TBD | SRC-03/06 | Belum dipilih |
| Q201, Q202, U201, R201 | Masing-masing 1 | Proteksi/power path/sense | TBD; kuantitas MOSFET final TBD | SRC-03/06 | Belum dipilih |
| U301, U302, L301, R301, C301 | Masing-masing 1 posisi awal | VR CPU | TBD; fase dan jumlah komponen final TBD | SRC-02/03/04/06 | Belum dipilih |
| C401, C402 | Masing-masing 1 posisi awal | Decoupling lokal/bulk | TBD; jumlah final per domain TBD | SRC-02/03/06 | Belum dipilih |
| U501, U601 | Masing-masing 1 opsional | Supervisor/clock | TBD; kebutuhan IC eksternal TBD | SRC-02/03/06 | Belum dipilih |
| U701 atau J701 | Alternatif, jumlah fisik TBD | RAM atau soket DDR4 usulan | TBD; jangan pasang kedua alternatif tanpa desain | SRC-01/02/03/05 | Belum dipilih |
| U801, J801 | Masing-masing 1, header opsional | Flash/programming | TBD | SRC-02/03/06 | Belum dipilih |
| U901, SW901, J901 | Masing-masing 1, J901 opsional | EC, tombol, keyboard/lid | TBD | SRC-02/03/06 | Belum dipilih |
| J1001 | 1 | M.2 NVMe usulan | TBD | SRC-02/03/07 | Belum dipilih |
| J1101, U1101, D1101 | Masing-masing 1 | USB, pembatas arus, ESD | TBD | SRC-02/03/06/07 | Belum dipilih |
| J1201, U1201, D1201 | Masing-masing 1, U1201 opsional | Panel/backlight/ESD | TBD | SRC-02/03/06/07 | Belum dipilih |
| J1401, U1401 | Masing-masing 1, sensor opsional | Kipas/thermal | TBD | SRC-03/06 | Belum dipilih |
| TP1501, TP1502, J1501 | Masing-masing 1 posisi awal; header opsional | Pengujian | TBD | SRC-02/03/06 | Belum dipilih |
| H1601, SH1601 | Masing-masing 1 posisi awal; shield opsional | Mekanik/EMI | TBD | SRC-03/06/07 | Belum dipilih |

Regulator awal, regulator RAM/peripheral, resistor pull, terminasi, kapasitor tambahan, konektor dan rangkaian kontrol belum dialokasikan satu per satu. BOM ini belum lengkap untuk pengadaan atau assembly.

### Perhitungan yang menunggu parameter

Tidak ada perhitungan numerik regulator, konektor atau termal yang dapat dipertanggungjawabkan saat ini. Lembar perhitungan nantinya harus menyimpan sumber dan corner untuk setiap input:

- Daya input: jumlah daya beban dan rugi konversi, termasuk daya transien dan inrush; estimasi arus input dari daya input dibagi tegangan input minimum. Tidak menggunakan daya nominal CPU sebagai total daya motherboard.
- Buck VR: gunakan metode controller, rentang Vin/Vout, switching frequency, target ripple dan arus puncak untuk induktor, saturasi, FET/DrMOS, kompensasi dan kapasitor. Persamaan buck ideal saja tidak membuktikan kestabilan loop atau kepatuhan VR.
- Sense: nilai dan disipasi dari ambang sense controller serta arus terburuk, memperhitungkan toleransi dan sambungan Kelvin.
- PDN: target impedansi awal ΔV yang diizinkan dibagi ΔI beban; evaluasi terhadap frekuensi, resonansi, DC bias dan parasitik paket/PCB. Bukan dasar menentukan jumlah kapasitor tanpa model.
- Konektor/jalur: gunakan arus kontinu/puncak, temperatur, derating, copper weight dan batas kenaikan suhu; verifikasi sekering, inrush dan SOA bersama power path.
- Thermal: estimasi tahanan termal sistem dari selisih batas temperatur dan ambient dibagi daya disipasi sebagai screening awal, lalu validasi model dan pengukuran vendor pada beban target.

## F. Sequencing dan kondisi fault

Tabel ini adalah rencana verifikasi, **bukan urutan platform Intel yang terbukti**. Tiap transisi belum memiliki ambang, waktu atau nama sinyal resmi. Urutan nyata harus diturunkan dari SRC-02/03/04 dan datasheet beban, termasuk constraint paralel antardomain.

| Peristiwa | Tindakan konseptual yang perlu dirancang | Prasyarat/bukti | Waktu/ambang | Status |
|---|---|---|---|---|
| Adaptor masuk | Proteksi/power path menilai input sebelum mengaktifkan beban | Polaritas, input valid, inrush dan fault dari vendor | TBD | BELUM TERVERIFIKASI |
| Daya siaga | Sediakan domain kontrol yang diwajibkan platform | Daftar rail siaga dan urutan EC/platform | TBD | BELUM TERVERIFIKASI |
| Permintaan menyala | Evaluasi tombol, izin EC/platform dan kesiapan sumber | Handshake, interlock, firmware EC | TBD | BELUM TERVERIFIKASI |
| Aktivasi rail | Terapkan dependency graph tiap regulator dan beban | Enable/PG, ramp, overshoot, reverse bias | TBD per rail | BELUM TERVERIFIKASI |
| Pelepasan reset | Penuhi stabilitas rail dan clock sesuai sumber | Polaritas reset, clock valid, PG resmi | TBD | BELUM TERVERIFIKASI |
| Memori/boot/display | Jalankan inisialisasi dan urutan panel yang sesuai | Firmware valid, training, spesifikasi panel | TBD | BELUM TERVERIFIKASI |
| Shutdown normal | Urutkan penonaktifan/reset dan discharge | Ketentuan CPU, RAM, flash, panel dan EC | TBD | BELUM TERVERIFIKASI |
| Input hilang/brownout | Tentukan reset, pemutusan dan pembuangan energi | UVLO, hold-up, larangan backfeed | TBD | BELUM TERVERIFIKASI |
| Overcurrent/short/OVP | Tentukan proteksi, fault latch dan aturan restart | Datasheet VR/power path dan batas beban | TBD | BELUM TERVERIFIKASI |
| Overtemperature/kipas gagal | Tentukan throttling/shutdown dan pemulihan | Ketentuan platform, sensor dan pendinginan | TBD | BELUM TERVERIFIKASI |

## G. PCB, SI/PI dan thermal

Usulan stackup hanya pada tingkat prinsip: gunakan PCB multilayer dengan referensi plane kontinu untuk jalur cepat dan distribusi daya yang dianalisis. Jumlah layer, ketebalan, material, tembaga, geometri trace, impedansi, via dan toleransi belum dipilih. Fab harus memberikan stackup untuk field solver sebelum penetapan constraint.

Buat kelompok routing terpisah untuk memori, storage, USB, display, clock dan kontrol. Isi batas skew, length matching, loss, crosstalk, via/stub dan coupling hanya dari panduan tepat untuk topologi dan revisi antarmuka. Hubungkan perubahan reference plane dengan jalur return yang benar. Hindari split plane pada jalur cepat dan tentukan posisi proteksi ESD dekat konektor menurut panduan komponen.

Decoupling membutuhkan loop suplai-return yang ditinjau, model kapasitor dengan derating dan simulasi impedansi PDN. Routing sense Kelvin/feedback dan switching nodes mengikuti controller yang dipilih. Pad/land pattern BGA, escape routing dan aturan NC/reserved menunggu sumber CPU dan kemampuan pabrik. Hubungan shield/chassis serta mounting harus didesain bersama mekanik dan EMI.

Analisis yang belum dilakukan: memory timing dan SI, kanal PCIe/USB/display, clock jitter, PI DC/AC dan transient, kestabilan VR, IR drop, thermal CPU/VR, pendinginan enclosure, serta pra-uji EMI/ESD. Tidak ada klaim bahwa layout atau thermal memenuhi batas.

## H. ERC dan review

ERC, DRC, SPICE, SI/PI dan simulasi thermal **tidak dijalankan**. Tidak ada skematik native/netlist yang bisa diperiksa. Pemeriksaan lokal tidak menemukan `kicad-cli`, `eeschema` atau `ngspice` di PATH; versi EDA tidak tersedia. Tidak ada paket yang dipasang. Karena ball map dan sumber wajib belum tersedia, tidak dibuat simbol/footprint BGA, berkas native EDA, atau PDF skematik yang menyiratkan koneksi tervalidasi. Hasil ini berupa spesifikasi teks dan diagram konsep.

Checklist review terbuka:

- [ ] Cocokkan ordering code, stepping, paket, jumlah bola dan dimensi dengan SRC-01/02.
- [ ] Rekam judul, nomor dokumen, revisi, halaman/tabel dan lokasi sah untuk setiap fakta hardware.
- [ ] Audit semua bola U1 termasuk power/ground, NC/reserved dan unit fungsi; tinjau footprint terhadap land pattern.
- [ ] Konfirmasi semua rail, sequencing, VR, strap, clock/reset dan batas listrik.
- [ ] Konfirmasi dukungan memori, lane mapping, antarmuka EC/flash, storage dan display untuk SKU ini.
- [ ] Lengkapi MPN, nilai/rating, toleransi, pin dan datasheet setiap komponen; selesaikan kalkulasi.
- [ ] Lengkapi tabel koneksi nyata dengan endpoint, domain dan sumber per baris; audit lintas lembar.
- [ ] Jalankan ERC/DRC pada EDA terpilih, tinjau pengecualian, SI/PI, thermal dan firmware.
- [ ] Lakukan review independen oleh engineer platform sebelum release fabrikasi.

## I. Rencana bring-up bertahap

Rencana harus dirinci dan disetujui engineer penanggung jawab berdasarkan prosedur vendor sebelum memberi daya. Nilai current limit, tegangan, ambang dan titik probing menunggu desain tervalidasi.

1. Tanpa daya: inspeksi assembly, polaritas/orientasi dan solder BGA; periksa short setiap domain sesuai metode vendor. Resistansi rail CPU yang rendah tidak otomatis berarti short; bandingkan dengan karakteristik platform.
2. Pastikan firmware EC/platform cocok dan sumber catu/probing tepat. Tentukan batas arus untuk tiap tahap dari anggaran beban dan inrush; jangan menginjeksikan daya ke rail CPU tanpa prosedur vendor yang mengizinkannya.
3. Uji input/proteksi dan domain siaga sesuai dependency graph yang disahkan; ukur rail, ripple dan arus. Hentikan jika melampaui batas yang disetujui.
4. Rekam enable/PG/reset dan ramp rail dengan alat ber-bandwidth sesuai. Bandingkan shutdown/fault dan power-on terhadap tabel sequencing bersumber.
5. Periksa clock dan pelepasan reset dengan probe yang sesuai; hindari loading jalur cepat dan gunakan titik ukur yang dirancang.
6. Boot dengan firmware motherboard/silikon yang valid; telusuri status EC/platform dan training RAM lewat mekanisme debug yang didukung.
7. Uji storage, USB dan panel bertahap, kemudian temperatur dan respons kipas pada beban yang disepakati. Uji fault hanya memakai prosedur vendor dan alat yang tepat.
8. Arsipkan revisi papan, firmware, alat, kondisi uji, waveform dan hasil; setiap perubahan hardware perlu review ulang terkait.

## J. Penghambat kesiapan fabrikasi

Release fabrikasi masih terhambat oleh identitas paket/stepping dan pinout; dokumen platform/VR; daftar rail dan sequencing; pilihan RAM serta topologi; lane mapping dan interface; pemilihan seluruh MPN dan rating; firmware dan EC; simbol/footprint serta netlist; mekanik/stackup; SI/PI dan thermal; verifikasi ERC/DRC; dan review independen.

Hasil run ini menyelesaikan keluaran konseptual A–J sejauh bukti lokal yang tersedia. Tidak ada detail pin, tegangan, timing, part number atau nilai terminasi yang direka untuk menutup kekurangan dokumen. Langkah teknis berikutnya bergantung pada tersedianya sumber yang cocok dan jawaban platform di bagian A.
