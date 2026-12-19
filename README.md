# Amaca: Aplikasi Percakapan Peer-to-Peer Berbasis Browser dengan Enkripsi RSA

<p align="center">
  <a href="https://adoptium.net/"><img src="https://img.shields.io/badge/Core-Java%2017-E76F00?style=flat-square&labelColor=3B4048&logo=openjdk&logoColor=white" alt="Java 17"></a>
  <a href="https://docs.oracle.com/en/java/javase/17/docs/api/java.desktop/javax/swing/package-summary.html"><img src="https://img.shields.io/badge/UI-Java%20Swing-007396?style=flat-square&labelColor=3B4048&logo=openjdk&logoColor=white" alt="Java Swing"></a>
  <a href="https://cheerpj.com/"><img src="https://img.shields.io/badge/Browser%20JVM-CheerpJ%204.3-654FF0?style=flat-square&labelColor=3B4048&logo=webassembly&logoColor=white" alt="CheerpJ 4.3"></a>
  <a href="#implementasi-kriptografi-rsa-dan-protokol-paket"><img src="https://img.shields.io/badge/Cryptography-RSA%202048--bit-DC2626?style=flat-square&labelColor=3B4048&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTEyIDJhNSA1IDAgMCAwLTUgNXYzSDZhMiAyIDAgMCAwLTIgMnY4YTIgMiAwIDAgMCAyIDJoMTJhMiAyIDAgMCAwIDItMnYtOGEyIDIgMCAwIDAtMi0yaC0xVjdhNSA1IDAgMCAwLTUtNXptLTMgNWEzIDMgMCAxIDEgNiAwdjNIOVY3eiIvPjwvc3ZnPg%3D%3D" alt="RSA 2048-bit"></a>
  <br>
  <a href="https://github.com/dmotz/trystero"><img src="https://img.shields.io/badge/P2P%20Signaling-Trystero%200.25-0D9488?style=flat-square&labelColor=3B4048&logo=github&logoColor=white" alt="Trystero 0.25"></a>
  <a href="https://webrtc.org/"><img src="https://img.shields.io/badge/Transport-WebRTC-2563EB?style=flat-square&labelColor=3B4048&logo=webrtc&logoColor=white" alt="WebRTC"></a>
  <a href="https://github.com/zxing/zxing"><img src="https://img.shields.io/badge/QR%20Code-ZXing%203.5.4-1F2937?style=flat-square&labelColor=3B4048&logo=github&logoColor=white" alt="ZXing 3.5.4"></a>
  <a href="https://pages.github.com/"><img src="https://img.shields.io/badge/Deployment-GitHub%20Pages-2DA44E?style=flat-square&labelColor=3B4048&logo=githubpages&logoColor=white" alt="GitHub Pages"></a>
</p>

---

## Daftar Isi

- [Ringkasan](#ringkasan)
- [Fitur dan Anti-fitur](#fitur-dan-anti-fitur)
- [Arsitektur Sistem](#arsitektur-sistem)
- [Implementasi Kriptografi RSA dan Protokol Paket](#implementasi-kriptografi-rsa-dan-protokol-paket)
- [Struktur Proyek](#struktur-proyek)
- [Cara Menggunakan](#cara-menggunakan)
- [Menjalankan dan Mengembangkan Secara Lokal](#menjalankan-dan-mengembangkan-secara-lokal)
- [Self-Hosting dan Konfigurasi Runtime](#self-hosting-dan-konfigurasi-runtime)
- [Catatan Keamanan dan Batasan](#catatan-keamanan-dan-batasan)

---

## Ringkasan

**Amaca** adalah aplikasi percakapan *peer-to-peer* (1-on-1) berbasis browser yang dirancang untuk bertukar teks secara langsung dengan enkripsi **RSA ~2048-bit** yang diimplementasikan dari nol di Java. Aplikasi ini menjalankan Java 17 dan antarmuka Swing di dalam browser melalui [CheerpJ](https://cheerpj.com/), memanfaatkan [Trystero](https://github.com/dmotz/trystero) untuk *peer discovery* dan komunikasi WebRTC, serta [ZXing](https://github.com/zxing/zxing) untuk menghasilkan QR code tautan undangan.

### Karakteristik Utama

- **Peer-to-peer**: Pesan dikirim langsung antar-browser melalui WebRTC; TURN server dapat dikonfigurasi apabila koneksi langsung terhalang NAT atau firewall.
- **Terenkripsi RSA**: Setiap sesi browser membangkitkan pasangan kunci RSA sendiri. Pesan dienkripsi memakai *public key* penerima sebelum dikirim dan didekripsi memakai *private key* lokal penerima.
- **Ephemeral**: Riwayat percakapan dan *private key* hanya berada di memori browser dan tidak disimpan setelah sesi ditutup.
- **Terdesentralisasi**: Tidak memerlukan API server ataupun database pusat untuk menjalankan fungsi intinya.
- **Self-hostable**: Berupa aplikasi web statis murni yang dapat di-fork dan di-host secara mandiri (lihat [Self-Hosting dan Konfigurasi Runtime](#self-hosting-dan-konfigurasi-runtime)).

### Skenario Penggunaan

- Bertukar pesan teks secara langsung antara dua browser.
- Memindahkan potongan teks dari satu perangkat ke perangkat lain melalui tautan atau QR code.
- Memeriksa input, blok integer, dan output proses matematis RSA secara langsung pada pesan yang benar-benar dikirim dan diterima.

---

## Fitur dan Anti-fitur

### Fitur

- **Room privat 1-on-1** menggunakan *room identifier* acak yang dapat dibagikan melalui tautan undangan (`#room=...`) atau **QR code**.
- **Pembangkitan kunci RSA ~2048-bit per sesi** langsung di browser (dua bilangan prima 1024-bit).
- **Pertukaran identitas dan kunci publik otomatis** saat dua partisipan bergabung dalam room yang sama.
- **Verifikasi fingerprint SHA-256** untuk dicocokkan oleh kedua partisipan sebelum percakapan diaktifkan.
- **Dukungan teks UTF-8 dan pesan multi-blok** hingga `4096` byte per pesan.
- **Delivery acknowledgement (`ACK`)** yang menandai pesan sebagai `[Delivered]` hanya setelah penerima berhasil mendekripsi dan merekonstruksi teks UTF-8 dengan valid.
- **RSA Inspector dan RSA Procedure Viewer** untuk meninjau langkah *key generation*, ringkasan pesan, dan perhitungan tiap blok (nilai privat `p`, `q`, `phi(n)`, dan `d` disembunyikan secara default hingga pengguna mencentang opsi pengungkapan).
- **Bebas pelacakan**: Tidak memuat skrip analitik, tracking, maupun telemetri.

### Anti-fitur

- Percakapan tidak pernah disimpan ke penyimpanan lokal (*local disk* / `localStorage`) dan tidak dapat dipulihkan setelah sesi browser berakhir.
- *Private key* tidak pernah keluar dari memori browser pembuatnya.
- Tidak ada server aplikasi pusat untuk menyimpan akun, kontak, atau riwayat obrolan.

---

## Arsitektur Sistem

Seluruh logika kriptografi, validasi paket, dan antarmuka pengguna ditulis dalam **Java 17 (Swing)** dan dikompilasi ke `amaca.jar`. Saat halaman dibuka, **CheerpJ 4.3** menjalankan JVM di dalam browser dan menghubungkan metode `native` pada `ConnectionAdapter` ke modul JavaScript di `index.html`, yang kemudian mengirim dan menerima paket melalui kanal WebRTC **Trystero 0.25.0**.

```mermaid
flowchart LR
    subgraph A["Browser Pengirim"]
        UI_A["ChatWindow (Java Swing / CheerpJ)"]
        RSA_A["Main + TextFormatting + ModularArithmetic + PacketHandler"]
        JS_A["ConnectionAdapter -> index.html (Trystero 0.25)"]
        UI_A --> RSA_A --> JS_A
    end

    NET(("WebRTC P2P / TURN"))

    subgraph B["Browser Penerima"]
        JS_B["index.html (Trystero 0.25) -> ConnectionAdapter"]
        RSA_B["PacketHandler + Main + ModularArithmetic + TextFormatting"]
        UI_B["ChatWindow (Java Swing / CheerpJ)"]
        JS_B --> RSA_B --> UI_B
    end

    JS_A -- "KEY / MSG (Ciphertext) / ACK" --> NET
    NET -- "KEY / MSG (Ciphertext) / ACK" --> JS_B
```

---

## Implementasi Kriptografi RSA dan Protokol Paket

Algoritma RSA pada Amaca ditulis secara eksplisit tanpa bergantung pada `KeyPairGenerator` bawaan Java agar setiap tahap perhitungannya transparan dan dapat diinspeksi.

### Parameter dan Algoritma RSA

| Komponen | Implementasi di Kode | File |
| :--- | :--- | :--- |
| Pembangkit prima `p`, `q` | Dua bilangan prima acak `1024-bit` (`p != q`) memakai `SecureRandom` dan uji primalitas **Miller-Rabin** (`25` ronde). | `src/PQGeneration.java` |
| Modulus & totien | `n = p * q` (~2048-bit, syarat `n >= 256`) dan `phi(n) = (p - 1)(q - 1)`. | `src/Main.java` |
| Eksponen publik `e` | Nilai tetap `e = 65537` dengan syarat `gcd(e, phi(n)) == 1`. | `src/Main.java`, `src/KeyGeneration.java` |
| Eksponen privat `d` | Dihitung menggunakan **Extended Euclidean Algorithm (`XGCD`)** sehingga `e * d mod phi(n) = 1` dan `0 <= d < phi(n)`. | `src/KeyGeneration.java` |
| Enkripsi & dekripsi blok | Eksponensiasi modular **Square-and-Multiply**: enkripsi `c_i = m_i^e mod n` (kunci publik penerima), dekripsi `m_i = c_i^d mod n` (kunci privat sendiri). | `src/ModularArithmetic.java`, `src/Main.java` |
| Pemecahan teks multi-blok | Teks di-encode ke `UTF-8`, ukuran blok `k` terbesar yang memenuhi `256^k <= n` (~255 byte untuk modulus ~2048-bit), dikonversi ke `BigInteger` positif (*unsigned*). | `src/TextFormatting.java` |
| Fingerprint kunci publik | Hash `SHA-256` dari `n(hex):e(hex)` yang diformat dalam blok 4 digit heksadesimal. | `src/Main.java` |

### Protokol Paket WebRTC

Seluruh paket dikirim dalam bentuk string teks pada action Trystero `rsa-packet` agar bilangan `BigInteger` 2048-bit tidak kehilangan presisi saat melewati lapisan JavaScript:

| Jenis Paket | Format | Fungsi & Validasi |
| :--- | :--- | :--- |
| Pertukaran Kunci | `KEY\|<base64DisplayName>\|<modulus>\|<exponent>` | Mengirim *display name* (1–32 karakter) dan kunci publik penerima (`n >= 256`, panjang bit `<= 4096`, `0 < e < n`). |
| Pesan Terenkripsi | `MSG\|<messageId>\|<byteLength>\|<blockCount>\|<c0>,<c1>,...` | Mengirim blok ciphertext desimal. Memvalidasi `1 <= byteLength <= 4096`, kesesuaian jumlah blok, serta `0 <= c_i < n` sebelum dekripsi. |
| Konfirmasi Terima | `ACK\|<messageId>` | Dikirim penerima setelah dekripsi dan dekode UTF-8 ketat berhasil; mengubah status pesan pengirim dari `[Sending]` ke `[Delivered]`. |

Batas pengamanan tambahan:
- Ukuran pesan plaintext maksimum: **`4096` byte UTF-8** (`PacketHandler.MAX_MESSAGE_BYTES`).
- Ukuran paket teks maksimum: **`100.000` karakter** (`PacketHandler.MAX_PACKET_CHARACTERS`).
- Batas kapasitas room: **2 partisipan** (koneksi peer ketiga ditolak pada tahap handshake).

---

## Struktur Proyek

```text
RSA-Encrypted-Messaging/
├── .github/
│   └── workflows/
│       └── deploy-pages.yml         # Pipeline GitHub Actions untuk build & deploy GitHub Pages
├── lib/
│   └── zxing-core-3.5.4.jar         # Library ZXing untuk pembuatan QR code
├── src/
│   ├── Main.java                    # Entry point, orkestrasi sesi, keygen, enkripsi/dekripsi, fingerprint
│   ├── PQGeneration.java            # Generator bilangan prima 1024-bit & uji Miller-Rabin
│   ├── KeyGeneration.java           # Extended Euclidean Algorithm (XGCD) & perhitungan eksponen d
│   ├── ModularArithmetic.java       # Eksponensiasi modular (Square-and-Multiply)
│   ├── TextFormatting.java          # Encoding UTF-8, pembagian & rekonstruksi blok BigInteger
│   ├── PacketHandler.java           # Pembuatan, parsing, dan validasi paket MSG & ACK
│   ├── ConnectionAdapter.java       # Jembatan metode native Java <-> JavaScript (CheerpJ)
│   ├── ChatWindow.java              # Antarmuka Swing (Start, Connection, Chat, RSA Inspector)
│   ├── QrCodePanel.java             # Komponen panel Swing untuk merender QR code
│   └── RsaPresentationRecord.java   # Pencatat & pemformat langkah RSA untuk RSA Procedure Viewer
├── build-browser.sh                 # Skrip kompilasi Java 17 dan pembuatan direktori dist/
├── index.html                       # Loader CheerpJ 4.3 & integrasi WebRTC Trystero 0.25.0
└── README.md
```

---

## Cara Menggunakan

1. **Buka aplikasi dan tunggu pembangkitan kunci selesai.**  
   Saat halaman dimuat, CheerpJ menjalankan aplikasi dan membangkitkan pasangan kunci RSA ~2048-bit. Tunggu hingga layar pemuatan menghilang dan status menampilkan `Keys ready. Create or join a room.`
2. **Masukkan Display name.**  
   Isi nama tampilan Anda (1–32 karakter) pada panel **Start**.
3. **Buat atau gabung ke room.**  
   - Klik **Create room** untuk membuat room baru dengan ID acak, atau
   - Tempel *Room ID* / *invitation link* dari lawan bicara ke kolom input lalu klik **Join room** (atau langsung buka tautan `#room=...` di browser).
4. **Bagikan tautan undangan atau QR code.**  
   Kirim *invitation link* yang tampil di panel **Connection**, atau pindai QR code dari perangkat lain.
5. **Cocokkan dan konfirmasi fingerprint di kedua sisi.**  
   Setelah peer terhubung dan kunci publik bertukar, bandingkan fingerprint `SHA-256` yang tampil di kedua browser melalui saluran terpisah. Klik **Confirm fingerprints** di **kedua browser** sebelum mulai mengirim pesan.
6. **Kirim pesan dan inspeksi proses RSA.**  
   Ketik pesan lalu tekan **Send**. Pesan akan berubah dari `[Sending]` menjadi `[Delivered]` setelah penerima berhasil mendekripsi dan mengembalikan `ACK`. Pilih salah satu pesan di daftar chat lalu klik **Show RSA procedure** untuk meninjau proses key generation, ringkasan UTF-8, dan nilai `m_i` serta `c_i` per blok.

---

## Menjalankan dan Mengembangkan Secara Lokal

### Prasyarat

- **[JDK 17](https://adoptium.net/)** atau versi lebih baru yang mendukung `--release 17`.
- **[Node.js dan NPM](https://nodejs.org/)** (untuk `npx http-server`) atau **Python 3** sebagai alternatif server HTTP statis.
- **Koneksi internet aktif** saat membuka aplikasi di browser, karena browser perlu memuat runtime CheerpJ 4.3, Trystero 0.25.0, serta layanan *peer discovery* WebRTC.

### Langkah 1: Build ke Direktori `dist/`

Clone repository ini, lalu jalankan perintah build sesuai sistem operasi Anda:

**Linux, macOS, atau Git Bash (Windows):**

```bash
./build-browser.sh
```

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force out/browser/classes, dist/out/browser, dist/lib | Out-Null
$sources = (Get-ChildItem src\*.java).FullName
javac --release 17 -cp lib/zxing-core-3.5.4.jar -d out/browser/classes $sources
jar --create --file out/browser/amaca.jar --main-class Main -C out/browser/classes .
Copy-Item index.html dist/index.html -Force
Copy-Item out/browser/amaca.jar dist/out/browser/amaca.jar -Force
Copy-Item lib/zxing-core-3.5.4.jar dist/lib/zxing-core-3.5.4.jar -Force
```

Perintah di atas mengompilasi seluruh file di `src/`, membuat `out/browser/amaca.jar`, dan menyalin aset siap produksi ke dalam direktori `dist/`.

### Langkah 2: Jalankan Local HTTP Server

Menggunakan Node.js (`npx`):

```bash
npx http-server dist -p 8000
```

Atau menggunakan Python 3:

```bash
python -m http.server 8000 --directory dist
```

Buka <http://localhost:8000> di browser Anda (buka pada dua tab atau dua perangkat berbeda untuk menguji percakapan 1-on-1).

> [!NOTE]
> Aplikasi **harus** dijalankan melalui HTTP server di browser (jangan membuka `dist/index.html` secara langsung melalui protokol `file://`). Aplikasi ini juga tidak dapat dijalankan sebagai aplikasi desktop via `java -jar out/browser/amaca.jar` karena metode `native` pada `ConnectionAdapter` diimplementasikan oleh JavaScript di browser melalui CheerpJ.

---

## Self-Hosting dan Konfigurasi Runtime

Amaca dirancang sebagai aplikasi web statis murni. Tidak ada proses Java, API server, ataupun database yang perlu dijalankan pada sisi server.

> [!IMPORTANT]
> Kedua partisipan hanya dapat saling menemukan apabila menggunakan *application identifier* (`io.github.arkeian.amaca` di `index.html`) dan *room identifier* yang sama. Instance yang di-host pada domain berbeda tidak dijamin selalu dapat terhubung apabila konfigurasi signaling atau jaringan berbeda.

### Deployment di GitHub Pages

1. Fork repository ini ke akun GitHub Anda.
2. Aktifkan GitHub Pages dengan sumber **GitHub Actions** pada pengaturan repository.
3. Workflow `.github/workflows/deploy-pages.yml` akan otomatis menjalankan `./build-browser.sh` dan men-deploy isi direktori `dist/` ke GitHub Pages setiap kali branch `main` diperbarui (atau saat dipicu manual melalui `workflow_dispatch`).

### Deployment di Static Hosting Lain

1. Jalankan build lokal (`./build-browser.sh` atau perintah PowerShell di atas) untuk menghasilkan direktori `dist/`.
2. Unggah seluruh isi `dist/` ke layanan static hosting yang mendukung **HTTPS**, dengan tetap mempertahankan struktur direktori berikut agar CheerpJ dapat memuat JAR aplikasi dan dependensi ZXing:
   - `index.html`
   - `out/browser/amaca.jar`
   - `lib/zxing-core-3.5.4.jar`

### Konfigurasi TURN Server (Runtime)

Secara default, Amaca berusaha membentuk koneksi WebRTC langsung antar-browser. Jika partisipan berada di balik NAT ketat atau firewall yang memblokir koneksi P2P langsung, tambahkan konfigurasi TURN server melalui `window.RSA_CHAT_TURN_SERVERS` sebelum `<script type="module">` di `index.html`:

```html
<script>
    window.RSA_CHAT_TURN_SERVERS = [{
        urls: ["turn:turn-server.example:3478"],
        username: "username",
        credential: "credential"
    }];
</script>
```

> [!WARNING]
> Jangan menyimpan kredensial TURN server produksi secara langsung di dalam repository publik.

---

## Catatan Keamanan dan Batasan

- **Textbook RSA untuk tujuan transparansi/edukasi**: Enkripsi dan dekripsi menggunakan RSA mentah per blok (`c_i = m_i^e mod n`) tanpa skema padding modern (seperti RSA-OAEP), tanpa autentikasi/tanda tangan digital per pesan, dan tanpa enkripsi hybrid (seperti AES-GCM dengan *ephemeral key* per pesan). Pendekatan ini memudahkan pemeriksaan matematis pada *RSA Procedure Viewer*, tetapi **tidak dirancang sebagai pengganti aplikasi pesan produksi untuk data rahasia berisiko tinggi**.
- **Verifikasi fingerprint dua arah**: Kedua partisipan wajib memeriksa dan mengonfirmasi fingerprint di masing-masing browser. Apabila satu sisi mengirim pesan sebelum sisi penerima menekan **Confirm fingerprints**, paket akan ditolak oleh penerima.
- **Keterbatasan room & waktu muat awal**: Setiap room dibatasi maksimal 2 partisipan. Pembangkitan dua prima 1024-bit dilakukan murni di dalam JVM browser (CheerpJ), sehingga waktu muat awal dapat memakan waktu beberapa detik hingga puluhan detik bergantung pada performa perangkat.
