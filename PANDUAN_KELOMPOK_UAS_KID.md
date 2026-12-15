# Panduan Kerja Kelompok UAS — Keamanan dan Integritas Data (KID)

**Mata Kuliah:** Keamanan dan Integritas Data (Data Security and Integrity)  
**Semester:** Ganjil 2026/2027 — S-1 Sains Data, UNESA  
**Durasi:** 2 minggu  
**Jumlah Anggota:** 3 orang (Windows & macOS)  
**Studi Kasus:** Pengiriman Dokumen Rahasia (Sending Confidential Documents)

---

## 1. Ringkasan Proyek

Proyek ini meminta kelompok membangun sistem sederhana berbasis Python untuk mengirim dokumen secara aman, mengujinya terhadap 5 skenario serangan, lalu menerapkan konsep yang sama saat mengirim laporan akhir ke email dosen.

Empat komponen kriptografi yang dipakai:

| Algoritma / Alat | Jenis Kunci | Properti yang Dijaga | Peran di Proyek |
|---|---|---|---|
| **AES-GCM** | Simetris | Confidentiality & integrity | Enkripsi isi file dokumen |
| **SHA-256** | Tanpa kunci | Integrity | Sidik jari (fingerprint) file untuk deteksi perubahan |
| **Ed25519** | Asimetris | Authentication & non-repudiation | Tanda tangan digital kelompok pada dokumen di notebook |
| **OpenPGP** (Kleopatra / GPG) | Asimetris + simetris | Confidentiality & authentication | Enkripsi + tanda tangan PDF laporan akhir sebelum dikirim ke email dosen |

> **Penting — Dua Pasang Kunci yang Berbeda:**  
> 1. **Kunci Ed25519** dibuat di dalam notebook Python (Part C). Public key (`public_key_Group_X.pem`) diunggah ke GitHub; private key (`private_key.pem`) disimpan lokal saja.  
> 2. **Kunci OpenPGP** dibuat di aplikasi Kleopatra (Windows) atau GPG (macOS) pada Part H. Public key OpenPGP (`.asc`) juga diekspor dan diunggah ke GitHub agar dosen bisa memverifikasi tanda tangan laporan. Private key OpenPGP jangan pernah dibagikan atau diunggah.

---

## 2. Deliverable (Hasil Akhir yang Dikumpulkan)

1. **Repository GitHub** berisi:
   - `UAS_KID_Notebook_EN.ipynb` yang semua selnya sudah dijalankan dan output-nya tampil lengkap.
   - `README.md` (penjelasan proyek, identitas kelompok, cara menjalankan di Windows/macOS, ringkasan hasil).
   - `public_key_Group_X.pem` (public key Ed25519 dari Part C).
   - `public_key_openpgp_Group_X.asc` (public key OpenPGP kelompok dari Part H).
   - File uji kelompok (minimal 3 file buatan sendiri: `.txt`, `.csv`, `.pdf`) atau script pembangkitnya.
   - `.gitignore` untuk mencegah file rahasia ikut ter-commit.
2. **Laporan Akhir (PDF, maksimal 8 halaman)** yang dikirim **terenkripsi dan bertanda tangan OpenPGP** (`.gpg` atau `.pgp`) ke email dosen:
   - Tujuan: `sabrinaamelialevi@unesa.ac.id`
   - Subjek: `UAS_KID_Group_X` (ganti `X` dengan nomor kelompok)
3. **Demo 10 menit** (presentasi singkat sistem, demo skenario serangan, dan tanya jawab).

---

## 3. Rekomendasi Pembagian Tugas (3 Orang)

Pembagian ini bisa disesuaikan dengan OS masing-masing. Untuk Part H (Kleopatra), lebih praktis bila eksekusi pengiriman email final dipegang anggota yang memakai Windows karena panduan dosen meminta screenshot langkah 5 dan 6 dari Kleopatra. Anggota yang memakai macOS tetap bisa mengerjakan kode Python, GitHub, laporan, atau verifikasi OpenPGP lewat terminal.

| Peran | Fokus Tugas | Deliverable Utama |
|---|---|---|
| **Anggota 1 (Lead Code & Setup)** | Setup repo GitHub + `.gitignore`, siapkan 3 file uji kelompok, kerjakan **Setup, Part A (SHA-256), Part B (AES-GCM + Skenario 1 & 2), Part C (Ed25519)** | Repo GitHub siap pakai, sel Setup–Part C jalan tanpa error |
| **Anggota 2 (Verifier, Package & Bonus)** | Kerjakan **Part D (Verifier + Skenario 3, 4, 5), Part E (Document Package + alasan urutan), Part F (Tabel Ringkasan)**, dan **Part I (Challenge 1 & 3 jika diambil)** | Sel Part D–F (dan I) selesai, semua output tersimpan di notebook |
| **Anggota 3 (Laporan, README & Pengiriman OpenPGP)** | Susun `README.md`, tulis laporan PDF (maks. 8 halaman termasuk 3 pertanyaan analisis & rekomendasi), eksekusi **Part G & Part H** (buat kunci OpenPGP, impor kunci dosen, enkripsi+sign PDF, kirim email, upload public key ke GitHub), atur alur demo 10 menit | `README.md`, laporan PDF final + `.gpg`, email terkirim, slide/alur demo |

**Aturan kolaborasi di notebook:**  
Hindari mengedit file `.ipynb` secara bersamaan di dua komputer berbeda karena konflik merge JSON di Jupyter sulit dibereskan. Gunakan salah satu cara ini:
- **Opsi 1 (Paling aman):** Kerjakan bergantian per branch/pull request di GitHub, atau bagi dulu kode di file `.py` terpisah lalu gabungkan ke notebook utama.
- **Opsi 2 (Google Colab):** Simpan satu salinan notebook di Google Drive kelompok, edit bergiliran, lalu unduh versi final `.ipynb` setelah semua sel dijalankan ulang dari atas sampai bawah (*Run All*).

---

## 4. Panduan Step-by-Step Pengerjaan

### Tahap 1 — Persiapan Lingkungan (Windows & macOS)

Pastikan Python **3.10 atau lebih baru** terpasang di komputer masing-masing (atau pakai Google Colab jika ingin langsung jalan di browser).

#### A. Setup Python Lokal

**Di Windows (PowerShell):**
```powershell
python --version
# Clone repo kelompok
git clone https://github.com/rava-andika/confidental-doc-sending.git
cd confidental-doc-sending

# Buat virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# Install library yang dibutuhkan
pip install -r requirements.txt
```

**Di macOS (Terminal / zsh):**
```bash
python3 --version
# Jika belum ada Python 3.10+, install lewat Homebrew: brew install python
git clone https://github.com/rava-andika/confidental-doc-sending.git
cd confidental-doc-sending

# Buat virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install library yang dibutuhkan
pip install --upgrade pip
pip install -r requirements.txt
```

> **Catatan macOS (Apple Silicon M1/M2/M3/M4):**  
> Paket `cryptography` sudah menyediakan wheel bawaan untuk macOS ARM64, jadi `pip install cryptography` langsung jalan selama `pip` terbaru (`pip install --upgrade pip`). Jika muncul error saat build, jalankan `pip install --upgrade pip setuptools wheel` dulu lalu ulangi.

Untuk membuka notebook di VS Code (Windows maupun macOS): install ekstensi **Python** dan **Jupyter**, buka `UAS_KID_Notebook_EN.ipynb`, lalu pilih kernel dari `.venv`.

#### B. Setup Git & `.gitignore` (Wajib Sebelum Commit Pertama)

Buat file `.gitignore` di root repository sebelum menjalankan notebook agar file kunci rahasia tidak pernah ter-commit ke GitHub:

```gitignore
# Wajib sesuai panduan Part G
private_key.pem
*.enc
*.pkg

# Tambahan keamanan & environment
.venv/
__pycache__/
.ipynb_checkpoints/
.env
*private*.asc
*secret*.asc
*secret*.gpg
.DS_Store
```

---

### Tahap 2 — Menyiapkan Data dan Konteks Kelompok (Setup Notebook)

1. Tentukan konteks dokumen kelompok (boleh tetap memakai dokumen rahasia umum, atau mengganti ke konteks setara seperti pengiriman transkrip akademik, surat keterangan magang, atau rekap nilai).
2. Di sel **Setup** notebook:
   - Ubah `GROUP = "Group_X"` sesuai nomor kelompok (misalnya `"Group_5"`).
3. Siapkan **minimal 3 file uji buatan kelompok sendiri** (ganti isi contoh bawaan di notebook):
   - File 1 (`.txt`): misalnya surat keterangan resmi dengan nama anggota kelompok / konteks kasus.
   - File 2 (`.csv`): misalnya tabel transkrip atau rekap data dengan NIM dan nama fiktif/kelompok.
   - File 3 (`.pdf`): satu file PDF asli buatan kelompok (bisa draft laporan, surat PDF, atau transkrip PDF). Simpan di folder `final_project/` atau unggah lewat sel upload jika memakai Colab.
4. Pastikan variabel `TEST_FILES` berisi minimal 3 file tersebut saat dicetak.

---

### Tahap 3 — Mengerjakan Kode Notebook (Part A sampai Part F)

Jalankan setiap sel secara berurutan dari atas ke bawah. Pastikan semua output terlihat sebelum menyimpan notebook.

#### Part A — SHA-256 Hashing
- **TASK A:** Loop semua file di `TEST_FILES`, hitung ukuran file (`p.stat().st_size`) dan hash SHA-256 (`fingerprint(p)`), lalu tampilkan dalam `pd.DataFrame` dengan kolom nama file, ukuran (byte), dan hash SHA-256.

#### Part B — AES-GCM Encryption (Skenario 1 & 2)
- **Skenario 1** sudah ada contohnya di notebook (membandingkan potongan byte file asli dengan file `.enc` untuk menunjukkan isi tidak bisa dibaca tanpa kunci).
- **TASK B.1:** Enkripsi seluruh file di `TEST_FILES` memakai `encrypt_file(..., AES_KEY)`, lalu dekripsi kembali memakai `decrypt_file(..., AES_KEY)` dan pastikan hasil dekripsinya sama persis (`==`) dengan byte file asli.
- **TASK B.2 (Skenario 2):**
  - Salin salah satu file `.enc` (agar file `.enc` asli tidak rusak).
  - Ubah 1 byte di dalam salinan tersebut (misalnya `data[20] ^= 0x01`).
  - Coba dekripsi dengan `decrypt_file(...)` di dalam blok `try ... except InvalidTag`.
  - Cetak pesan bahwa dekripsi gagal dan modifikasi terdeteksi, lalu simpan kesimpulan ke variabel `RESULT_S2`.

#### Part C — Ed25519 Digital Signatures
- Ubah `KEY_PASSWORD` dari teks contoh ke password kelompok sendiri.
  - **Peringatan keamanan:** Panduan meminta password kunci tidak ikut diunggah ke GitHub. Sebelum mengunggah notebook ke GitHub, jangan biarkan password asli tertinggal di sel kode. Cara paling bersih: gunakan `os.environ.get("KEY_PASSWORD", ...)` atau `getpass.getpass()`, atau hapus password asli dari kode sebelum push (pastikan output sel tetap rapi).
- Jalankan sel pembuatan key pair hingga terbentuk `private_key.pem` dan `public_key_Group_X.pem`.
- **TASK C:** Tanda tangani semua file di `TEST_FILES` memakai `sign_file(p, private_key)` sehingga setiap file memiliki file `.sig` masing-masing.

#### Part D — Verifier & Skenario Serangan 3, 4, 5
- **TASK D.1:** Tulis fungsi `verify(document_path, sig_path, public_key_path)` dengan syarat:
  - Hanya membaca public key dari file `.pem` memakai `serialization.load_pem_public_key(Path(public_key_path).read_bytes())`. **Jangan pernah** mengakses variabel `private_key` di dalam fungsi ini.
  - Memanggil `pub_key.verify(sig_bytes, doc_bytes)` di dalam `try ... except InvalidSignature`.
  - Mengembalikan dict `{"valid": True, "reason": "..."}` jika cocok, atau `{"valid": False, "reason": "..."}` jika gagal (tanpa crash).
  - Uji pada semua file di `TEST_FILES` beserta `.sig`-nya; semua harus mengembalikan `valid: True`.
- **TASK D.2 (Skenario 3 — Mengubah dokumen yang sudah ditandatangani):**
  - Buat salinan dokumen yang sudah ditandatangani, ubah isinya (misalnya 1 kata/angka), lalu verifikasi memakai `.sig` asli dan `PUBLIC_PATH`.
  - Harus menghasilkan `valid: False`. Simpan hasilnya ke `RESULT_S3`.
- **TASK D.3 (Skenario 4 — Mengirim dokumen palsu mengatasnamakan kelompok lain):**
  - Buat key pair baru milik penyerang (`attacker_priv = Ed25519PrivateKey.generate()`).
  - Buat dokumen palsu, tanda tangani dengan `attacker_priv`, lalu verifikasi menggunakan `PUBLIC_PATH` milik kelompok asli.
  - Harus menghasilkan `valid: False`. Simpan hasilnya ke `RESULT_S4`.
- **TASK D.4 (Skenario 5 — Mengubah dokumen dan menghitung ulang hash-nya):**
  - Bekerja pada salinan `scores.csv` agar file asli tidak rusak.
  - Pastikan salinan punya `.sha256` dan `.sig` asli terlebih dahulu (atau pakai `.sig` milik `scores.csv` asli).
  - Simulasikan penyerang mengubah isi salinan file (misalnya mengganti nilai mahasiswa) **lalu memanggil `save_hash(...)` ulang** untuk menimpa file `.sha256`.
  - Bandingkan hasil `check_hash(...)` (simpan ke `RESULT_S5_HASH` — akan bernilai `True`, artinya pengecekan hash saja tertipu) dengan hasil `verify(...)` (simpan ke `RESULT_S5_SIG` — akan bernilai `valid: False`, artinya tanda tangan digital tetap mendeteksi serangan).

#### Part E — Document Package (Enkripsi + Tanda Tangan)
- **TASK E.1:** Buat dua fungsi:
  - `send_package(document_path, aes_key, private_key)` -> menghasilkan satu file paket (misalnya `.pkg` berformat JSON dengan field base64 untuk `nonce`, `ciphertext`, `signature`, dan `filename`, atau format biner sederhana).
  - `open_package(package_path, aes_key, public_key_path)` -> memverifikasi paket, lalu mengembalikan isi dokumen jika valid, atau menolak beserta alasan yang jelas jika tidak valid.
- Tentukan urutan operasi kelompok (pilih salah satu dan konsisten):
  - **Encrypt-then-Sign:** Enkripsi dokumen dengan AES-GCM terlebih dahulu -> tanda tangani `(nonce + ciphertext)` dengan Ed25519. Saat membuka: verifikasi tanda tangan dulu memakai public key, baru dekripsi.
  - **Sign-then-Encrypt:** Tanda tangani dokumen asli dengan Ed25519 -> gabungkan `(dokumen + tanda tangan)` lalu enkripsi dengan AES-GCM. Saat membuka: dekripsi dulu, baru verifikasi tanda tangan.
- Uji `open_package` pada 2 kondisi:
  1. Paket utuh -> berhasil dibuka dan isinya sama dengan dokumen asli.
  2. Paket yang diubah 1 byte -> ditolak dengan pesan alasan yang jelas.
- **TASK E.2:** Tulis jawaban di sel Markdown notebook: urutan apa yang dipilih, alasan teknisnya, dan minimal 1 keunggulan dari urutan yang tidak dipilih.

#### Part F — Ringkasan Hasil Skenario
- **TASK F:** Isi kolom `"result"` di DataFrame `summary` untuk Skenario 1 sampai 5 dengan hasil nyata dari eksekusi variabel `RESULT_S2` hingga `RESULT_S5_SIG`. Tabel ini nanti dimasukkan juga ke laporan.

#### Part I — Challenge Bonus (Opsional, Tambah Poin)
Jika waktu masih cukup, prioritaskan **Challenge 1** dan **Challenge 3** dulu karena keduanya bisa dikerjakan mandiri di notebook tanpa menunggu kelompok lain:
- **Challenge 1 (Document Version Blockchain):** Buat list blok dengan field `{"version", "document_hash", "previous_hash", "block_hash"}` untuk beberapa versi dokumen/laporan, lalu buat fungsi validasi rantai dan tunjukkan bahwa mengubah versi lama membuat validasi gagal.
- **Challenge 3 (Quantum-Ready dengan ML-DSA):** Gunakan `from dilithium_py.ml_dsa import ML_DSA_65`, ukur ukuran public key, private key, signature, serta waktu keygen/sign/verify, lalu bandingkan dengan Ed25519 dalam satu tabel.
- **Challenge 2 (Secret Message Exchange):** Hanya jika sudah mendapat kelompok partner dari dosen. Tukar file terenkripsi + bertanda tangan via OpenPGP dua arah, lalu masukkan screenshot hasil dekripsi dan verifikasi ke laporan.

---

### Tahap 4 — Menyusun Laporan Akhir (Maksimal 8 Halaman)

Gunakan struktur ringkas agar tidak melebihi batas **8 halaman** (PDF):

1. **Halaman Judul / Header Singkat** (Judul, Nomor Kelompok, Nama & NIM 3 anggota, Link Repository GitHub).
2. **Studi Kasus & Arsitektur Sistem** — Jelaskan konteks pengiriman dokumen rahasia serta peran masing-masing algoritma (AES-GCM, SHA-256, Ed25519, OpenPGP) terhadap CIA + authentication/non-repudiation.
3. **Implementasi Sistem & Document Package** — Ringkas 3 file uji kelompok, tabel hash SHA-256, cara kerja enkripsi, verifier, dan **alasan pemilihan urutan Document Package** (Encrypt-then-Sign vs Sign-then-Encrypt).
4. **Pengujian 5 Skenario Serangan** — Masukkan tabel ringkasan dari Part F beserta penjelasan singkat dan bukti output/screenshot.
5. **Jawaban 3 Pertanyaan Analisis Wajib:**
   - **Pertanyaan 1:** Mengapa pengecekan berbasis hash saja bisa dikalahkan di Skenario 5, sedangkan tanda tangan digital tidak bisa?  
     *(Poin inti: SHA-256 tidak memakai kunci rahasia sehingga penyerang bisa menghitung ulang hash dokumen palsu; Ed25519 membutuhkan private key pengirim yang tidak dimiliki penyerang.)*
   - **Pertanyaan 2:** Saat mengirim laporan ke dosen, kunci milik siapa yang dipakai untuk mengenkripsi dan kunci milik siapa yang dipakai untuk menandatangani? Mengapa keduanya tidak boleh ditukar?  
     *(Poin inti: Enkripsi memakai **public key dosen** agar hanya dosen dengan private key-nya yang bisa membuka. Tanda tangan memakai **private key kelompok** agar dosen bisa memverifikasi keaslian pengirim memakai public key kelompok. Jika ditukar: mengenkripsi dengan kunci kelompok membuat siapa saja pemilik public key bisa membaca / dosen tidak bisa mendekripsi, dan kelompok tidak mungkin menandatangani memakai private key dosen karena tidak memilikinya.)*
   - **Pertanyaan 3:** Bagaimana private key kelompok seharusnya disimpan, dan apa yang harus dilakukan jika bocor?  
     *(Poin inti penyimpanan: simpan terenkripsi dengan passphrase kuat, izin file terbatas, backup offline/password manager, jangan pernah commit ke Git/GitHub. Jika bocor: segera cabut/revoke kunci lama dengan revocation certificate, beri tahu penerima/dosen bahwa kunci lama tidak valid lagi, buat key pair baru, publikasikan public key baru, dan audit dokumen yang pernah ditandatangani sejak perkiraan kebocoran.)*
6. **Bukti Pengiriman OpenPGP** — Screenshot proses Sign & Encrypt (Langkah 5 dan 6 Part H).
7. **Rekomendasi Keamanan** — Rekomendasi praktis berdasarkan hasil uji sistem (manajemen kunci, rotasi kunci, distribusi kunci simetris AES lewat enkripsi asimetris, perlindungan metadata/passphrase).
8. *(Opsional)* **Hasil Challenge Bonus** (Blockchain versi dokumen, perbandingan ML-DSA vs Ed25519, atau bukti tukar pesan dengan kelompok partner).

> **Tips Urutan Screenshot Part H (Penting!):**  
> Panduan Part H meminta screenshot langkah 5 dan 6 (proses Sign/Encrypt PDF laporan) dimasukkan *ke dalam laporan*. Agar tidak bingung karena file PDF-nya sendiri yang sedang dienkripsi:
> 1. Ekspor dulu PDF draft laporan lengkap (tanpa screenshot Part H).
> 2. Lakukan simulasi Sign/Encrypt pada draft tersebut di Kleopatra/GPG, ambil screenshot langkah 5 dan 6.
> 3. Masukkan screenshot ke dalam dokumen laporan, lalu ekspor **PDF final** (misalnya `Laporan_UAS_KID_Group_X.pdf`).
> 4. Lakukan **Sign & Encrypt ulang satu kali lagi** pada PDF final tersebut untuk menghasilkan file `.gpg` final yang dikirim ke email dosen.

---

### Tahap 5 — OpenPGP & Pengiriman Email ke Dosen (Part H)

Informasi kunci publik dosen dari file `kunci_publik_dosen_KID.asc`:
- **User ID:** `sabrina <sabrinaamelialevi@unesa.ac.id>`
- **Masa Berlaku:** `10/12/2026` s.d. `10/12/2029`
- **Tipe:** `255-bit EdDSA`
- **Fingerprint:** `9427 8645 31E9 6A90 354F 8C54 1DBE 118E AB88 6731`

Selalu cocokkan fingerprint di atas setelah mengimpor kunci dosen untuk memastikan file kunci benar dan tidak rusak.

#### Jalur A — Di Windows (Menggunakan Kleopatra / Gpg4win — Disarankan untuk Pengirim Final)

1. Unduh dan install **Gpg4win** dari `https://gpg4win.org`, lalu buka **Kleopatra**.
2. Buat key pair OpenPGP kelompok:
   - Klik **File -> New OpenPGP Key Pair**.
   - Isi **Name** dengan nama kelompok (misalnya `Group X UAS KID`) dan **Email** dengan email ketua kelompok.
   - Buat **Passphrase** yang kuat dan catat di tempat aman (bukan di GitHub).
   - *(Disarankan)* Simpan juga revocation certificate jika ditawarkan, dan backup private key secara offline.
3. Impor kunci publik dosen:
   - Klik **Import**, lalu pilih file `kunci_publik_dosen_KID.asc`.
   - Klik dua kali sertifikat `sabrina <sabrinaamelialevi@unesa.ac.id>` untuk memastikan fingerprint-nya cocok (`9427 8645 ... AB88 6731`).
   - Jika diminta saat enkripsi, sertifikasi/konfirmasi bahwa kunci tersebut memang milik penerima.
4. Enkripsi dan tanda tangani laporan PDF final:
   - Klik **Sign/Encrypt** di toolbar Kleopatra, lalu pilih file `Laporan_UAS_KID_Group_X.pdf`.
   - Centang **Sign as** -> pilih kunci OpenPGP kelompok.
   - Centang **Encrypt for others** -> pilih kunci `sabrina <sabrinaamelialevi@unesa.ac.id>`.
   - *(Opsional)* Boleh juga centang **Encrypt for me** jika ingin kelompok tetap bisa membuka kembali file `.gpg` tersebut untuk pengecekan, tetapi pastikan **Encrypt for others** tetap terisi kunci dosen.
   - **Ambil screenshot tampilan ini (Langkah 5).**
5. Klik **Sign / Encrypt**, masukkan passphrase kunci kelompok.
   - Setelah selesai, akan muncul file `Laporan_UAS_KID_Group_X.pdf.gpg` (atau `.pgp`).
   - **Ambil screenshot layar konfirmasi/hasil file ini (Langkah 6).**
6. Ekspor kunci publik OpenPGP kelompok untuk GitHub:
   - Di daftar sertifikat Kleopatra, klik kanan kunci kelompok -> klik **Export** (bukan *Export Secret Keys*!).
   - Simpan sebagai `public_key_openpgp_Group_X.asc`.
   - Pastikan isi file dibuka di Notepad diawali `-----BEGIN PGP PUBLIC KEY BLOCK-----` (bukan `PRIVATE KEY BLOCK`).

#### Jalur B — Di macOS (Alternatif untuk Anggota Mac)

Kleopatra merupakan bagian dari Gpg4win (Windows). Di macOS, cara paling stabil dan gratis adalah memakai **GnuPG (`gpg`) lewat Homebrew** (atau bisa memakai GUI **GPG Keychain** dari `gpgtools.org` untuk manajemen kunci, lalu tetap menandatangani/enkripsi lewat terminal).

1. Install GnuPG di Terminal macOS:
   ```bash
   brew install gnupg
   gpg --version
   ```
2. Buat key pair OpenPGP kelompok:
   ```bash
   gpg --full-generate-key
   ```
   - Pilih tipe default (`ECC (sign and encrypt)` atau `RSA and RSA`), masa berlaku (misalnya `1y` atau `2y`), isi nama kelompok, email ketua kelompok, dan passphrase.
3. Impor kunci publik dosen dan cek fingerprint-nya:
   ```bash
   gpg --import kunci_publik_dosen_KID.asc
   gpg --fingerprint sabrinaamelialevi@unesa.ac.id
   ```
   Pastikan fingerprint yang muncul adalah `9427 8645 31E9 6A90 354F 8C54 1DBE 118E AB88 6731`.
4. Enkripsi dan tanda tangani PDF laporan:
   ```bash
   gpg --sign --encrypt \
       --local-user "email_ketua@contoh.com" \
       --recipient "sabrinaamelialevi@unesa.ac.id" \
       --trust-model always \
       --output Laporan_UAS_KID_Group_X.pdf.gpg \
       Laporan_UAS_KID_Group_X.pdf
   ```
   Masukkan passphrase saat diminta. Perintah ini menghasilkan `Laporan_UAS_KID_Group_X.pdf.gpg` yang kompatibel 100% dengan Kleopatra milik dosen.
5. Ekspor **public key** OpenPGP kelompok (format ASCII `.asc`) untuk diunggah ke GitHub:
   ```bash
   gpg --armor --export "email_ketua@contoh.com" > public_key_openpgp_Group_X.asc
   ```
   Verifikasi baris pertama file dengan `head -n 2 public_key_openpgp_Group_X.asc` — harus bertuliskan `-----BEGIN PGP PUBLIC KEY BLOCK-----`.

#### Langkah Kirim Email ke Dosen

1. Buka email (gunakan email ketua kelompok yang didaftarkan pada kunci OpenPGP).
2. Isi:
   - **To:** `sabrinaamelialevi@unesa.ac.id`
   - **Subject:** `UAS_KID_Group_X` (ganti `X` dengan nomor kelompok)
   - **Body email:** Perkenalan singkat (nomor kelompok, nama + NIM ketiga anggota, link repository GitHub, serta informasi bahwa public key OpenPGP kelompok sudah tersedia di repository GitHub untuk verifikasi tanda tangan).
   - **Attachment:** `Laporan_UAS_KID_Group_X.pdf.gpg` (jangan kirim PDF mentah tanpa enkripsi).
3. Kirim email dan simpan bukti kirimnya.

---

### Tahap 6 — Finalisasi GitHub & Persiapan Demo 10 Menit

#### Cek Akhir Repository GitHub (Part G + Kebersihan Repo)

Sebelum mengumpulkan link GitHub, cek seluruh isi repository:

- [ ] `UAS_KID_Notebook_EN.ipynb` sudah dijalankan dari atas sampai bawah (*Restart & Run All*) dan semua output sel (termasuk tabel Part A, hasil B–E, dan tabel ringkasan Part F) tersimpan serta tampil di GitHub.
- [ ] `README.md` lengkap (judul, anggota kelompok, cara instalasi Windows & macOS, struktur folder, ringkasan 5 skenario serangan).
- [ ] `public_key_Group_X.pem` (Ed25519) ada di repository.
- [ ] `public_key_openpgp_Group_X.asc` (OpenPGP) ada di repository dan header-nya `PUBLIC KEY BLOCK`.
- [ ] `.gitignore` sudah mencantumkan `private_key.pem`, `*.enc`, `*.pkg`.
- [ ] **TIDAK ADA** `private_key.pem`, **TIDAK ADA** private key OpenPGP, dan **TIDAK ADA** password kunci asli di commit maupun riwayat Git.

#### Pembagian Waktu Demo 10 Menit (3 Orang)

| Menit | Pembicara | Materi |
|---|---|---|
| 00:00 – 02:30 | Anggota 1 | Konteks kasus, 3 file uji, arsitektur algoritma, demo cepat Part A–C (SHA-256, AES-GCM, Ed25519) |
| 02:30 – 06:30 | Anggota 2 | Demo Verifier, 5 skenario serangan (fokus Skenario 2, 3, 4, 5), Document Package + alasan urutan, dan bonus (jika ada) |
| 06:30 – 08:30 | Anggota 3 | Penjelasan OpenPGP untuk pengiriman laporan ke dosen, jawaban ringkas 3 pertanyaan analisis, rekomendasi keamanan |
| 08:30 – 10:00 | Semua | Tanya jawab dengan dosen |

---

## 5. Checklist Jadwal 2 Minggu

- **Hari 1–2:** Buat repo GitHub + `.gitignore`, setup Python lokal (Windows & Mac) atau Colab, siapkan 3 file uji kelompok.
- **Hari 3–5:** Selesaikan kode Part A, B, C, D, E, F di notebook. Pastikan semua skenario serangan (1–5) berjalan sesuai target.
- **Hari 6–8:** Kerjakan challenge bonus (opsional: Challenge 1 & 3), rapikan `README.md`, mulai menulis laporan PDF (maks. 8 halaman).
- **Hari 9–10:** Review isi laporan (pastikan 3 pertanyaan analisis terjawab tajam), buat kunci OpenPGP, impor kunci dosen, ambil screenshot langkah 5 & 6 pada draft, finalisasi PDF.
- **Hari 11–12:** Sign & encrypt PDF final, unggah `public_key_Group_X.pem` dan `public_key_openpgp_Group_X.asc` ke GitHub, audit repo agar bebas private key/password, kirim email ke `sabrinaamelialevi@unesa.ac.id`.
- **Hari 13–14:** Latihan demo 10 menit bertiga dengan timer.
