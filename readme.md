# MeUse / UseCloud --- Master Project Specification

**Dokumen:** `project.md`\
**Status:** Spesifikasi produk dan teknis untuk implementasi\
**Bahasa produk:** Bahasa Indonesia sebagai default, dengan struktur
siap dilokalkan\
**Platform:** Web responsif, mobile-first\
**Stack utama:** Lovable/React + Supabase + GitHub + Vercel\
**Prinsip:** Security-first, storage global, Git asli, tidak ada kuota
tetap per pengguna selama kapasitas global tersedia.

------------------------------------------------------------------------

## 0. Instruksi wajib untuk AI implementer

Dokumen ini adalah sumber kebenaran utama proyek. Implementasikan
seluruh bagian sesuai spesifikasi ini. Jangan mengubah keputusan
arsitektur, menghilangkan fitur, membuat perilaku palsu/simulasi, atau
menganggap tombol UI sebagai fitur yang sudah bekerja.

### Aturan implementasi

1.  Baca seluruh `project.md` sebelum mengubah kode.
2.  Jangan meminta klarifikasi untuk keputusan yang sudah ditetapkan di
    dokumen ini.
3.  Jangan membuat folder atau struktur direktori baru sebagai bagian
    dari deliverable proyek yang diminta. Pertahankan struktur project
    Lovable yang sudah ada. Seluruh spesifikasi proyek berada dalam satu
    file `project.md`. Jangan membuat file dokumentasi tambahan.
4.  Jangan menaruh semua source code aplikasi ke dalam satu file
    raksasa. Aturan satu file berlaku untuk dokumen spesifikasi ini,
    bukan larangan teknis terhadap pemisahan source code yang memang
    diwajibkan framework yang sudah ada.
5.  Gunakan Supabase sebagai database dan authentication utama, GitHub
    sebagai penyedia Git/repository, dan Vercel sebagai hosting frontend
    serta backend/serverless yang sesuai.
6.  Jangan membangun Git server sendiri atau menambahkan Gitea sebagai
    pengganti GitHub. GitHub adalah provider repository yang dipilih.
7.  Jangan menganggap Supabase Storage dari beberapa project otomatis
    menjadi satu bucket. Implementasikan Storage Router di server.
8.  Jangan pernah mengekspos Supabase secret/service-role key, GitHub
    App private key, GitHub installation token, Vercel secret, atau
    secret lain ke browser, source map, log, URL, atau respons API.
9.  Jangan mengandalkan validasi frontend untuk keamanan. Semua
    otorisasi dan validasi wajib diulang di server/database.
10. Jangan percaya `user_id`, `owner_id`, `role`, `is_admin`, `node_id`,
    `repository_id`, path, ukuran file, atau quota dari request client.
    Ambil identitas dari session yang diverifikasi dan ambil hak akses
    dari database yang dipercaya.
11. Jangan memberi admin akses otomatis ke isi file pribadi pengguna.
    Admin dapat melihat metadata, total penggunaan, status, dan audit
    yang diizinkan. Akses isi file hanya melalui prosedur break-glass
    yang tercatat, terbatas, beralasan, dan dapat diaudit.
12. Jangan mengklaim fitur selesai sebelum diuji. Setiap fitur harus
    mempunyai pengujian positif, negatif, dan lintas pengguna.
13. Jika ada konflik antara UI lama dan dokumen ini, pertahankan data
    pengguna dan migrasikan secara aman. Jangan menghapus tabel, bucket,
    file, atau repository tanpa rencana migrasi dan backup.
14. Gunakan versi dependency yang dipin dan lockfile yang konsisten.
    Verifikasi dokumentasi resmi terbaru untuk API Supabase, GitHub
    Apps, dan Vercel sebelum implementasi.
15. Semua tindakan destruktif harus meminta konfirmasi eksplisit dan
    menyediakan penanganan kegagalan.

### Definisi selesai

Fitur hanya dianggap selesai apabila: - UI terhubung ke backend nyata; -
server memvalidasi identitas, hak akses, input, dan batas kapasitas; -
data tersimpan secara konsisten; - kegagalan parsial ditangani; - log
audit tersedia untuk tindakan sensitif; - pengujian akses pengguna lain
dan percobaan bypass parameter lulus; - tidak ada secret yang bocor ke
client atau log.

------------------------------------------------------------------------

# 1. Ringkasan produk

## 1.1 Nama dan positioning

**MeUse --- UseCloud**

Tagline: **Your Personal Cloud & Code Space**

MeUse adalah platform cloud personal untuk menyimpan file dan mengelola
source code. Produk menggabungkan pengalaman file manager seperti cloud
drive dengan repository Git asli yang terhubung ke GitHub.

## 1.2 Tujuan produk

Pengguna dapat: - menyimpan, mencari, melihat, mengedit, mengunduh, dan
menghapus file; - mengelola folder dan arsip ZIP; - membuat
repository; - mengimpor ZIP menjadi isi repository; - melihat README
Markdown dengan tampilan GitHub-like; - melakukan clone, pull, push,
commit, branch, tag, dan melihat riwayat Git; - mengelola file melalui
web atau terminal; - menggunakan kapasitas penyimpanan global yang
tersedia tanpa kuota tetap per akun.

Admin dapat: - melihat daftar pengguna; - melihat total file dan total
pemakaian setiap pengguna; - melihat penggunaan global dan penggunaan
setiap storage node; - menambah, menonaktifkan, menguji, dan mengelola
storage node; - mengelola status akun dan keamanan tanpa dapat
sembarangan membaca file privat pengguna.

## 1.3 Prinsip produk

-   Tidak ada batas kuota tetap per user selama storage global masih
    mempunyai ruang yang dapat digunakan.
-   Kapasitas global adalah batas nyata. Jika semua node penuh atau
    tidak sehat, upload baru ditolak dengan pesan yang jelas.
-   Tidak boleh ada klaim "unlimited storage" secara literal. Tampilkan
    "kapasitas mengikuti ruang global yang tersedia".
-   File Storage dan Git Repository adalah dua jenis penyimpanan berbeda
    dan harus dilaporkan terpisah.
-   Repository menggunakan GitHub sebagai Git provider.
-   Database dan metadata terpusat di Supabase Primary.
-   File Storage dapat dibagi ke beberapa project Supabase melalui
    Storage Router.
-   Semua operasi sensitif dilakukan server-side.

------------------------------------------------------------------------

# 2. Keputusan arsitektur final

## 2.1 Komponen utama

  -----------------------------------------------------------------------
  Komponen                Teknologi               Tanggung jawab
  ----------------------- ----------------------- -----------------------
  Frontend                React + TypeScript pada UI, routing, editor,
                          project Lovable         file browser

  Hosting                 Vercel                  Frontend deployment dan
                                                  server-side API sesuai
                                                  runtime

  Database utama          Supabase PostgreSQL     Profil, metadata,
                                                  repository mapping,
                                                  node registry, audit

  Authentication          Supabase Auth           Email/password, Google
                                                  OAuth, session

  File storage            Supabase Storage di     Blob/file pengguna
                          beberapa project        

  Storage Router          Server-side API         Memilih node, upload,
                                                  download, delete, quota
                                                  global

  Git provider            GitHub App              Membuat dan mengelola
                                                  repository Git

  Git authorization       MeUse Git Gateway/API   Token MeUse, validasi
                                                  user dan akses
                                                  repository

  ZIP processing          Worker/server-side job  Validasi, ekstraksi,
                                                  dan impor arsip

  Monitoring              Database metrics + logs Kapasitas, kesehatan
                                                  node, audit, job status
  -----------------------------------------------------------------------

## 2.2 Diagram arsitektur

``` text
Browser / Android
       |
       | HTTPS + Supabase Auth session
       v
MeUse Frontend (Lovable / Vercel)
       |
       v
Vercel Server API / Server-side Functions
       |
       +------ Supabase Primary
       |        - Auth
       |        - PostgreSQL
       |        - RLS
       |        - Metadata
       |
       +------ Storage Router
       |        |
       |        +---- Supabase Storage Node A
       |        +---- Supabase Storage Node B
       |        +---- Supabase Storage Node C
       |        +---- Supabase Storage Node ...
       |
       +------ Git Gateway
       |        |
       |        +---- GitHub App
       |                  |
       |                  +---- GitHub repositories
       |
       +------ ZIP Job Processor
```

## 2.3 Batas tanggung jawab

-   Supabase Primary adalah sumber kebenaran untuk user, metadata file,
    mapping node, hak akses, dan audit.
-   Supabase Storage nodes hanya menyimpan object file. Jangan membuat
    database pengguna terpisah pada setiap node.
-   GitHub adalah sumber kebenaran untuk commit, branch, tag, dan Git
    object.
-   MeUse menyimpan mapping antara user MeUse dan repository GitHub.
-   Vercel menjalankan API yang cocok untuk request singkat dan
    streaming yang didukung. Pekerjaan berat/berdurasi panjang harus
    memakai worker yang sesuai, bukan dipaksakan dalam request
    serverless.
-   Browser tidak berkomunikasi langsung dengan Supabase Storage node
    tambahan menggunakan secret key.

------------------------------------------------------------------------

# 3. Aturan kapasitas global dan kuota pengguna

## 3.1 Tidak ada kuota tetap per akun

**Keputusan wajib:** akun pengguna tidak memiliki batas penyimpanan
tetap seperti 100 MB, 1 GB, atau 5 GB.

Pengguna dapat memakai ruang sebanyak yang tersedia dan diizinkan oleh
kebijakan global. Pengguna A boleh menggunakan 800 MB dan pengguna B 100
MB jika total kapasitas global masih mencukupi. Jangan membatasi
pengguna berdasarkan angka kuota per akun yang dibuat secara statis.

## 3.2 Batas global

Kapasitas efektif global dihitung dari node yang: - berstatus aktif; -
lulus health check; - tidak dalam status maintenance; - mempunyai
kapasitas yang dikonfigurasi dan diverifikasi; - dapat menerima operasi
upload.

Rumus konseptual:

``` text
global_capacity = sum(capacity_bytes of eligible nodes)
global_used = sum(actual bytes stored on eligible nodes)
global_reserved = bytes reserved by in-progress uploads
global_available = global_capacity - global_used - global_reserved
```

Jangan menganggap `used_bytes` di database selalu benar. Lakukan
rekonsiliasi berkala terhadap object storage dan catat selisihnya.

## 3.3 Kebijakan upload

-   Sebelum upload, buat reservation atomik untuk ukuran file yang
    diketahui.
-   Untuk upload yang ukuran akhirnya belum diketahui, gunakan batas
    upload server-side dan reservation bertahap.
-   Jangan menerima ukuran dari browser sebagai bukti ukuran sebenarnya.
-   Setelah upload selesai, verifikasi object dan ukuran aktual.
-   Jika gagal, lepaskan reservation.
-   Jika upload berhasil tetapi metadata gagal disimpan, jalankan
    kompensasi/reconciliation agar object yatim tidak dibiarkan tanpa
    catatan.
-   Jika kapasitas global tidak cukup, tolak upload dengan
    `INSUFFICIENT_GLOBAL_CAPACITY`.
-   Jika node gagal, pilih node sehat lain sebelum menerima upload.
-   Jangan menempatkan file baru pada node yang sedang draining,
    maintenance, atau tidak sehat.

## 3.4 Fair-use tanpa quota per user

Tidak ada quota tetap per user, tetapi perlindungan penyalahgunaan tetap
wajib: - rate limit upload dan download; - batas ukuran maksimum per
satu operasi berdasarkan konfigurasi sistem; - batas jumlah job
bersamaan per user berdasarkan proteksi layanan, bukan kuota storage
permanen; - deteksi abuse, spam, malware, dan penggunaan tidak wajar; -
admin dapat menangguhkan akun yang melanggar kebijakan setelah tindakan
tercatat.

Fair-use tidak boleh diam-diam berubah menjadi kuota storage per user.

## 3.5 Pemisahan penggunaan

Tampilkan dua angka berbeda: 1. **Cloud Files Usage:** total ukuran file
pengguna yang tersimpan di seluruh Supabase Storage nodes. 2. **Git
Repository Usage:** ukuran repository GitHub, jika tersedia dari
provider/API.

Jangan menjumlahkan kedua angka sebagai satu nilai yang seolah-olah
semuanya disimpan di Supabase.

------------------------------------------------------------------------

# 4. Authentication dan profil

## 4.1 Metode login

-   Google OAuth melalui Supabase Auth.
-   Email + password.
-   Login username + password melalui endpoint server-side.
-   Register username, email, password.
-   Logout.
-   Pemulihan password melalui email.
-   Verifikasi email sesuai konfigurasi Auth.
-   Session refresh dan revoke sesuai dukungan Supabase Auth.

Password minimum 8 karakter. Terapkan pemeriksaan password yang tidak
umum/bocor jika tersedia. Jangan membuat hash password sendiri; Supabase
Auth yang mengelola kredensial.

## 4.2 Username login

Supabase Auth password sign-in menggunakan email/phone, bukan username
native. Implementasikan username login dengan alur aman: 1. Client
mengirim username dan password ke endpoint login. 2. Server
menormalisasi username. 3. Server melakukan lookup username secara
terkontrol. 4. Server mengambil email yang terkait. 5. Server
menggunakan mekanisme Supabase Auth yang didukung untuk verifikasi
password dan session. 6. Respons tidak boleh mengungkap apakah username
atau email tertentu terdaftar. 7. Terapkan rate limit per IP dan
identifier, serta jeda/backoff untuk percobaan gagal. 8. Jangan membuat
endpoint publik yang mengembalikan email dari username. 9. Jangan
mencatat password, OTP, access token, atau refresh token ke log.

Jangan menggunakan RPC publik yang membocorkan mapping username-email.

## 4.3 Register

Input: - username; - email; - password.

Validasi: - username dinormalisasi menjadi lowercase untuk uniqueness; -
username 3--24 karakter; - hanya huruf kecil, angka, underscore, dan
dash; - tidak boleh mengandung spasi atau karakter kontrol; - email
valid; - password minimal 8 karakter; - username tidak boleh memakai
reserved names seperti `admin`, `support`, `api`, `root`, `system`,
`meuse`.

Buat profil melalui proses server/database yang aman setelah Auth user
berhasil dibuat. Tangani kasus Auth user tercipta tetapi profile gagal
dibuat dengan retry/cleanup yang konsisten.

## 4.4 Google OAuth

-   Konfigurasi Google provider pada Supabase Auth.
-   Redirect URI harus sesuai domain resmi.
-   Validasi callback dan state/PKCE sesuai library/provider.
-   Jika profil belum ada, arahkan ke onboarding untuk memilih username.
-   Jangan mengizinkan pengguna mengganti `auth.uid()` atau
    menghubungkan akun Google milik orang lain.
-   Account linking harus memerlukan bukti kepemilikan kedua metode.

## 4.5 Session

-   Gunakan Supabase client resmi.
-   Verifikasi identitas pada server dengan token/session yang valid.
-   Untuk operasi sensitif, gunakan identitas hasil verifikasi server,
    bukan data dari body.
-   Logout harus membersihkan session client dan melakukan revoke sesuai
    mekanisme yang tersedia.
-   Perubahan role atau status akun harus diperiksa server-side; jangan
    hanya bergantung pada JWT lama yang mungkin belum diperbarui.

------------------------------------------------------------------------

# 5. Halaman dan pengalaman pengguna

## 5.1 Design system

Arah visual mengikuti tampilan MeUse saat ini: - mobile-first; - pastel
glassmorphism; - latar belakang putih kebiruan dengan gradasi lavender,
cyan, dan pink yang lembut; - aksen biru untuk aksi utama; - teks gelap
dengan kontras tinggi; - kartu membulat besar; - blur hanya untuk
lapisan dekoratif, bukan untuk konten penting; - editor kode memakai
tema gelap; - animasi ringan dan tidak mengganggu; - responsif untuk
layar Android kecil maupun desktop.

Jangan mengubah desain menjadi dashboard generik penuh kartu tanpa
hierarki. Pertahankan identitas visual MeUse.

## 5.2 Navigasi utama

Mobile: - Beranda; - File; - Repository; - Profil.

Desktop: - Sidebar navigasi; - area konten utama; - panel informasi
storage bila relevan.

Menu Admin hanya tampil kepada admin yang role-nya diverifikasi server.
Menyembunyikan menu bukan mekanisme keamanan.

## 5.3 Landing page

Halaman pertama untuk pengunjung yang belum login: - logo dan nama
MeUse; - headline dan penjelasan singkat; - manfaat cloud storage; -
fitur repository Git; - ZIP manager; - penjelasan bahwa kapasitas
mengikuti ketersediaan storage global; - tombol "Masuk"; - tombol
"Daftar Sekarang"; - tombol Google sebagai metode rekomendasi; - tautan
Terms, Privacy, dan status layanan.

Jangan tampilkan secret API, Supabase key privat, atau detail internal
yang berisiko. "Pemanggilan API" berarti frontend memakai API server
MeUse yang terdokumentasi, bukan menampilkan credential.

## 5.4 Login page

Elemen: - Continue with Google; - username; - password; - tombol
Masuk; - lupa password; - tautan Daftar.

Tampilkan error generik yang tidak membocorkan keberadaan akun.

## 5.5 Register page

Elemen: - username; - email; - password; - konfirmasi password bila
diperlukan; - indikator aturan password; - tombol Daftar; - Google
sign-up.

## 5.6 Dashboard

Tampilkan: - sapaan dan username; - total file; - total ukuran file
pengguna; - jumlah repository; - shortcut upload; - shortcut repository
baru; - file terbaru; - repository terbaru; - status storage global
secara ringkas jika aman untuk publik; - notifikasi job upload/extract.

Jangan menampilkan data pengguna lain.

## 5.7 File Manager

Fitur: - upload satu atau banyak file; - drag/drop pada desktop; - file
picker pada Android; - pencarian; - filter tipe file; - urut nama,
tanggal, dan ukuran; - tampilan grid/list; - folder virtual; -
preview; - download; - rename; - move; - copy bila didukung; - delete ke
trash/soft delete; - restore; - permanent delete dengan konfirmasi; -
informasi ukuran, MIME, tanggal, dan lokasi node yang tidak membocorkan
credential.

Jenis preview: - gambar: PNG, JPG, JPEG, GIF, WebP, SVG dengan
sanitasi; - teks: TXT, MD, JSON, CSV, log; - kode: HTML, CSS, JS, TS,
JSX, TSX, Python, SQL, dan format teks lain; - PDF melalui viewer
aman; - audio/video melalui player yang aman jika tipe dan ukuran
didukung; - tipe lain: informasi file dan download.

Jangan mengeksekusi HTML/JS yang diupload dalam origin aplikasi utama.
Preview HTML harus memakai sandbox terisolasi, tanpa akses credential,
cookie, atau API internal.

## 5.8 File editor

-   editor teks/kode;
-   autosave dengan status jelas;
-   manual save;
-   dirty-state indicator;
-   undo/redo sesuai editor;
-   syntax highlighting;
-   download file;
-   konflik update ditangani dengan version/ETag atau updated timestamp;
-   jangan overwrite perubahan terbaru tanpa mendeteksi konflik;
-   batas ukuran editor dikonfigurasi.

Editor tidak boleh mengubah file milik pengguna lain dengan memanipulasi
`file_id`.

## 5.9 ZIP Manager

Dua mode: - **Open ZIP:** lihat isi arsip tanpa mengekstrak
seluruhnya; - **Extract ZIP:** ekstrak ke folder tujuan.

Pilihan impor ke repository: - upload ZIP dan otomatis ekstrak; - upload
ZIP sebagai arsip biasa; - buka ZIP, pilih item, lalu ekstrak manual.

Saat impor ZIP ke repository: - pengguna memilih repository tujuan; -
pengguna memilih root folder/tujuan; - preview daftar file sebelum
impor; - tampilkan jumlah file dan perkiraan ukuran hasil; - proses
melalui job; - hasil masuk ke working tree/repository sesuai proses
commit yang dijelaskan pada bagian Git.

Keamanan ZIP: - cegah path traversal (`../`, absolute path, drive path,
null byte); - normalisasi separator; - tolak symlink atau entri khusus
yang tidak didukung; - batas jumlah entri; - batas ukuran total hasil
ekstraksi; - batas rasio kompresi; - batas kedalaman folder; - deteksi
arsip bersarang sesuai kebijakan; - validasi CRC bila library
mendukung; - scan malware bila tersedia; - jangan mengeksekusi file
hasil ekstraksi; - ekstraksi ke area sementara dan publish hanya setelah
seluruh validasi lulus; - hapus temporary objects jika job gagal atau
dibatalkan.

## 5.10 Repository page

Daftar repository: - nama; - deskripsi; - private/public; - bahasa utama
jika dapat diketahui; - waktu update; - ukuran jika provider
menyediakannya; - tombol buka; - tombol clone; - menu rename,
visibility, dan delete.

Repository detail: - breadcrumb; - nama dan deskripsi; - tab Code,
Issues/Activity jika tersedia dalam scope, Commits, Branches, Tags,
Settings; - file browser; - README preview; - clone URL; - tombol
Download ZIP; - branch selector; - commit hash terbaru; - waktu update.

Jangan menampilkan fitur Issues/Pull Requests sebagai fitur aktif
kecuali benar-benar terintegrasi dengan GitHub API.

## 5.11 README Markdown preview

README harus dirender seperti GitHub: - heading; - paragraph; -
bold/italic/strikethrough; - ordered/unordered list; - task list; -
table; - blockquote; - inline code dan fenced code block; - syntax
highlighting; - link; - gambar; - horizontal rule; - badge/image
eksternal sesuai kebijakan keamanan.

Keamanan Markdown: - gunakan parser Markdown yang terawat; - sanitasi
HTML hasil render; - nonaktifkan raw HTML atau sanitasi secara ketat; -
tolak `javascript:` dan skema berbahaya; - link eksternal memakai
`rel="noopener noreferrer"` dan kebijakan target yang aman; - gambar
eksternal tidak boleh dapat membaca token atau data privat; - jangan
memuat SVG eksternal sebagai HTML aktif; - batasi ukuran README dan
jumlah gambar; - jangan pernah mengeksekusi code block.

README preview dan file editor adalah mode berbeda. Preview tidak boleh
mengeksekusi source code.

## 5.12 Profile dan settings

-   username;
-   email;
-   avatar;
-   provider login;
-   ubah password melalui Auth;
-   daftar sesi/perangkat jika didukung;
-   revoke sesi;
-   personal Git tokens;
-   preferensi tema;
-   preferensi bahasa;
-   delete account dengan re-authentication dan proses penghapusan
    terencana.

------------------------------------------------------------------------

# 6. GitHub dan repository system

## 6.1 Provider Git

Gunakan **GitHub App**, bukan satu personal access token admin yang
dibagikan ke semua pengguna.

GitHub App: - dipasang pada organisasi GitHub yang dikelola pemilik
MeUse; - hanya diberi permission minimum; - membuat repository untuk
pengguna; - memberi akses repository sesuai mapping MeUse; - menggunakan
installation access token yang singkat masa berlakunya; - private
repository menjadi default; - semua operasi diperiksa oleh MeUse.

Jangan menyimpan GitHub App private key di frontend. Simpan sebagai
secret server-side pada Vercel atau secret manager yang sesuai.

## 6.2 Model repository

Setiap repository MeUse mempunyai: - `id` internal UUID; - `owner_id`
MeUse; - `github_repository_id`; - `github_owner`; -
`github_repo_name`; - `default_branch`; - `visibility`; - `clone_url`; -
`created_at`; - `updated_at`; - `deleted_at` bila soft delete.

GitHub repository ID adalah identifier provider, bukan pengganti
pemeriksaan ownership MeUse.

## 6.3 Create repository

1.  Verifikasi session pengguna.
2.  Validasi nama dan deskripsi.
3.  Pastikan nama unik sesuai kebijakan MeUse.
4.  Pastikan user berhak membuat repository dan tidak suspended.
5.  Buat repository melalui GitHub App.
6.  Simpan mapping di database.
7.  Jika penyimpanan mapping gagal, jalankan kompensasi: tandai job
    gagal dan hapus repository provider yang baru dibuat bila aman.
8.  Catat audit event.
9.  Kembalikan metadata repository yang aman.

## 6.4 Full Git operations

Harus mendukung: - `git clone`; - `git fetch`; - `git pull`; -
`git push`; - `git commit`; - `git branch`; - `git checkout`; -
`git merge` sesuai kemampuan Git client; - `git tag`; - `git log`; -
`git diff`; - `git remote`.

GitHub tetap menjalankan Git Smart HTTP. MeUse menyediakan
credential/token flow yang aman.

## 6.5 Autentikasi Git

Jangan menaruh token permanen dalam clone URL atau menyarankan command
yang menyimpan token plaintext di shell history.

Sediakan: - personal Git token yang dibuat dari halaman Settings; -
scope minimum; - tanggal kedaluwarsa; - revoke; - hash token disimpan di
database; - token hanya ditampilkan satu kali; - rate limit dan audit
penggunaan.

Credential helper Git direkomendasikan. Dokumentasikan konfigurasi aman
untuk Termux dan desktop. Jika memakai HTTPS Basic Auth, token dipakai
sebagai password sesuai mekanisme provider, bukan password akun MeUse.

MeUse Git token harus diverifikasi server-side, lalu server
mengotorisasi operasi terhadap repository mapping dan hak akses. Jangan
menganggap possession of token memberi akses ke seluruh repository.

## 6.6 GitHub App permission

Tentukan permission minimum berdasarkan fitur yang benar-benar
digunakan. Umumnya kebutuhan repository dapat mencakup: - Contents:
read/write; - Metadata: read; - Administration: hanya jika
membuat/mengelola repository memerlukannya; - Webhooks: hanya bila
diperlukan untuk sinkronisasi.

Jangan meminta permission organisasi yang tidak diperlukan.
Dokumentasikan setiap permission dan alasan teknisnya.

## 6.7 Webhook

Gunakan webhook GitHub untuk: - push event; - repository
rename/delete; - perubahan default branch; - sinkronisasi metadata.

Validasi signature webhook menggunakan secret server-side. Tolak request
dengan signature invalid. Terapkan idempotency berdasarkan delivery ID.
Jangan mempercayai payload webhook tanpa verifikasi.

## 6.8 GitHub availability dan rate limits

-   Tangani GitHub API rate limit dan secondary rate limit.
-   Cache metadata yang aman.
-   Gunakan retry dengan exponential backoff dan jitter untuk error
    sementara.
-   Jangan retry operasi non-idempotent tanpa idempotency strategy.
-   Tampilkan status provider jika GitHub sedang bermasalah.
-   Jangan mengklaim repository berhasil dibuat sebelum GitHub
    mengonfirmasi dan mapping tersimpan.

------------------------------------------------------------------------

# 7. Global Storage Manager

## 7.1 Fungsi

Admin dapat: - melihat seluruh storage node; - menambahkan node; -
menguji koneksi node; - mengaktifkan/menonaktifkan node; - mengatur
kapasitas alokasi; - melihat kapasitas, terpakai, tersedia,
reservation; - melihat health status; - melihat error terakhir; -
melakukan maintenance/drain; - memulai rekonsiliasi; - melihat file
count dan byte count per node; - melihat pengguna yang memakai node
berdasarkan metadata yang diizinkan.

## 7.2 Form tambah node

Field: - nama node; - Supabase Project URL; - Supabase publishable/anon
key jika diperlukan oleh integrasi; - Supabase secret/service-role key
untuk operasi server-side; - kapasitas alokasi dalam byte; - status
awal: pending verification.

Key secret harus dikirim hanya melalui HTTPS ke endpoint admin
server-side, divalidasi, dienkripsi, dan tidak dikembalikan lagi ke
client.

Jangan menyimpan secret dalam tabel yang dapat dibaca role
`authenticated`. Pilihan yang disarankan: - secret manager; - Vercel
encrypted environment variables untuk jumlah node yang kecil dan proses
perubahan terkontrol; atau - penyimpanan terenkripsi dengan envelope
encryption dan KMS/key encryption key terpisah.

Jika secret disimpan di database: - ciphertext saja; - key enkripsi
tidak berada di database yang sama; - gunakan authenticated encryption
seperti AES-256-GCM; - nonce unik per enkripsi; - simpan key version; -
rotasi dan audit; - jangan pernah log plaintext.

## 7.3 Validasi node

Sebelum node aktif: 1. Validasi format URL dan domain HTTPS. 2. Tolak
localhost/private network/metadata IP untuk mencegah SSRF. 3. Validasi
project/key ke endpoint resmi Supabase yang diharapkan. 4. Uji akses
bucket yang diperlukan. 5. Pastikan bucket dibuat dengan private access.
6. Jalankan test upload kecil ke prefix sementara. 7. Verifikasi
download dan delete test object. 8. Bersihkan test object. 9. Simpan
hasil test dan waktu pemeriksaan. 10. Admin harus mengaktifkan node
setelah test lulus.

Jangan mengizinkan URL arbitrer menjadi tujuan request server. Gunakan
allowlist host Supabase dan validasi DNS/IP untuk mencegah SSRF.

## 7.4 Node lifecycle

Status: - `pending`; - `active`; - `degraded`; - `maintenance`; -
`draining`; - `disabled`; - `failed`.

Node yang dihapus dari sistem tidak boleh membuat file pengguna hilang.
Penghapusan node berarti: - hentikan penempatan file baru; - migrasikan
object yang masih dipakai atau pertahankan node sampai kosong; -
verifikasi checksum dan ukuran; - update metadata secara atomik; - baru
izinkan credential dicabut.

Jangan menyediakan tombol hard delete node yang masih berisi object
tanpa prosedur migrasi dan konfirmasi berlapis.

## 7.5 Pemilihan node

Gunakan weighted least-utilized / best-fit dengan syarat: - node
active; - health check valid; - ruang cukup termasuk reservation; -
tidak draining; - tidak maintenance.

Tambahkan lock/atomic reservation agar dua upload bersamaan tidak
menghabiskan kapasitas yang sama.

------------------------------------------------------------------------

# 8. Admin Panel

## 8.1 Akses

-   Role admin ditetapkan hanya oleh proses server yang dipercaya.
-   Jangan mengambil role dari user-editable metadata.
-   Jangan membuat tombol "jadikan admin" untuk pengguna biasa.
-   Admin login tetap melalui Supabase Auth.
-   Admin dapat diwajibkan MFA/re-authentication untuk tindakan
    sensitif.
-   Semua endpoint admin memeriksa role dari sumber data server-side.
-   RLS tetap aktif. Jangan mengandalkan UI untuk menyembunyikan data.

## 8.2 Admin Dashboard

Tampilkan: - total registered users; - active users; - suspended
users; - total cloud files; - total cloud storage used; - total Git
repositories; - GitHub provider status; - global storage capacity; -
global storage used; - global storage available; - reserved bytes; -
active/degraded/failed nodes; - upload/extract job success/failure; -
recent security events.

## 8.3 User Management

Tabel pengguna: - username; - email yang sesuai izin admin; - user ID
internal yang dipotong/masked bila tidak perlu; - tanggal daftar; -
status akun; - jumlah file; - total ukuran file; - jumlah repository; -
pemakaian Git bila tersedia; - aktivitas terakhir; - status verifikasi
email.

Admin dapat: - mencari user; - filter status; - membuka ringkasan
penggunaan; - suspend/unsuspend; - mencabut sesi melalui proses yang
didukung; - melihat audit aktivitas; - memulai proses delete account
sesuai kebijakan.

Admin tidak dapat: - melihat password; - mengambil refresh token; -
membaca secret GitHub; - membaca Supabase secret; - melihat isi file
privat secara default; - mengganti ownership file tanpa audit dan proses
khusus; - mengambil alih akun tanpa prosedur terkontrol.

## 8.4 User Usage Detail

Saat admin membuka user: - total cloud storage bytes; - total file
count; - pemakaian per storage node; - penggunaan per tipe file; -
jumlah repository; - Git repository size jika tersedia; - upload
terbaru; - delete terbaru; - job gagal; - status akun; - audit events
yang relevan.

Total pemakaian dihitung dari metadata terverifikasi dan direkonsiliasi
dengan storage provider. Tampilkan kapan terakhir direkonsiliasi.

## 8.5 Storage Node Admin

Tampilkan: - nama; - project reference yang aman; - status; - kapasitas
alokasi; - terpakai; - tersedia; - utilization percentage; - jumlah
object; - latency/health; - last check; - last error; - tombol test; -
tombol maintenance; - tombol drain; - tombol disable.

Jangan tampilkan key lengkap. Gunakan masked value/fingerprint.

## 8.6 Break-glass file access

Jika benar-benar diperlukan untuk dukungan: - default disabled; - hanya
admin khusus; - alasan wajib; - re-authentication/MFA; - scope satu
object dan waktu terbatas; - approval kedua untuk kasus sensitif jika
memungkinkan; - signed URL sangat singkat dan tidak dicatat dalam log; -
audit event mencatat siapa, kapan, alasan, dan object ID; - pengguna
diberi notifikasi jika sesuai kebijakan.

Jangan membuat fitur admin "lihat semua file" tanpa batas.

## 8.7 Admin Audit Log

Catat: - admin login; - user suspend/unsuspend; - node
add/test/activate/disable/drain; - secret rotation; - file break-glass
access; - delete account; - repository deletion/transfer; -
quota/capacity configuration change; - failed privileged action.

Audit log append-only untuk role biasa. Perubahan audit harus sangat
dibatasi dan tidak dapat dilakukan melalui client.

------------------------------------------------------------------------

# 9. Database schema

Gunakan Supabase PostgreSQL sebagai database utama. Semua tabel yang
dapat diakses melalui Data API harus mempunyai RLS. Tabel internal
sensitif sebaiknya berada pada schema private yang tidak diekspos.

Nama tabel dan kolom berikut adalah rancangan kanonis. Implementer boleh
menyesuaikan tipe/constraint bila diperlukan, tetapi tidak boleh
menghilangkan kontrol keamanan atau makna datanya.

## 9.1 `profiles`

  Kolom            Tipe            Keterangan
  ---------------- --------------- -----------------------------
  id               uuid PK         sama dengan `auth.users.id`
  username         text unique     lowercase
  email            text            email profil
  display_name     text nullable   nama tampilan
  avatar_path      text nullable   path avatar
  account_status   enum/text       active/suspended/deleting
  created_at       timestamptz     dibuat
  updated_at       timestamptz     diperbarui

## 9.2 `user_roles`

  Kolom        Tipe            Keterangan
  ------------ --------------- ------------------------
  user_id      uuid PK/FK      user
  role         text            user/admin/super_admin
  granted_by   uuid nullable   pemberi role
  created_at   timestamptz     waktu

Hanya backend/admin bootstrap tepercaya yang boleh mengubah role. Jangan
gunakan `profiles.role` yang dapat diubah pengguna.

## 9.3 `storage_nodes`

  Kolom               Tipe            Keterangan
  ------------------- --------------- --------------------------------------
  id                  uuid PK         node ID
  name                text            nama
  project_ref         text            identifier non-secret
  project_url         text            URL tervalidasi
  public_key          text nullable   publishable/anon jika dibutuhkan
  secret_ref          text            pointer secret manager, bukan secret
  capacity_bytes      bigint          kapasitas alokasi
  used_bytes          bigint          hasil rekonsiliasi
  reserved_bytes      bigint          reservation aktif
  status              text            lifecycle status
  last_health_check   timestamptz     pemeriksaan
  last_error_code     text nullable   kode error aman
  created_at          timestamptz     dibuat
  updated_at          timestamptz     diperbarui

Secret plaintext tidak boleh berada di tabel ini. Jika ciphertext
disimpan di tabel private, gunakan envelope encryption dan key
eksternal.

## 9.4 `storage_objects`

  Kolom              Tipe                   Keterangan
  ------------------ ---------------------- ------------------------------------
  id                 uuid PK                object ID
  owner_id           uuid FK                pemilik
  node_id            uuid FK                node
  bucket_name        text                   bucket
  object_path        text                   path unik
  original_name      text                   nama tampilan
  safe_name          text                   nama object yang aman
  mime_detected      text                   MIME hasil deteksi
  size_bytes         bigint                 ukuran aktual
  checksum_sha256    text                   checksum jika tersedia
  object_status      text                   pending/active/deleted/quarantined
  parent_folder_id   uuid nullable          folder virtual
  created_at         timestamptz            dibuat
  updated_at         timestamptz            diperbarui
  deleted_at         timestamptz nullable   soft delete

Unique constraint untuk kombinasi node, bucket, dan object path.

## 9.5 `folders`

-   id;
-   owner_id;
-   parent_id nullable;
-   name;
-   normalized_name;
-   created_at;
-   updated_at;
-   deleted_at.

Folder adalah metadata virtual. Pastikan parent folder dimiliki user
yang sama dan tidak membentuk cycle.

## 9.6 `repositories`

-   id;
-   owner_id;
-   github_repository_id;
-   github_owner;
-   github_repo_name;
-   description;
-   visibility;
-   default_branch;
-   clone_url;
-   provider_status;
-   created_at;
-   updated_at;
-   deleted_at.

`github_repository_id` harus unique. Nama repository dinormalisasi dan
divalidasi. Jangan mengandalkan nama sebagai authorization key.

## 9.7 `repository_members`

-   id;
-   repository_id;
-   user_id;
-   permission: read/write/admin;
-   invited_by;
-   created_at.

Setiap operasi harus memeriksa permission. Owner tetap memiliki kontrol
tertinggi.

## 9.8 `git_tokens`

-   id;
-   user_id;
-   token_hash;
-   token_prefix;
-   token_name;
-   scopes;
-   expires_at;
-   last_used_at;
-   revoked_at;
-   created_at.

Token plaintext hanya ditampilkan satu kali. Hash token menggunakan
algoritma hash kriptografis yang sesuai untuk token berentropi tinggi.
Jangan simpan token plaintext.

## 9.9 `upload_jobs`

-   id;
-   owner_id;
-   job_type;
-   source_name;
-   target_folder_id nullable;
-   target_repository_id nullable;
-   expected_bytes;
-   actual_bytes;
-   status;
-   progress;
-   error_code;
-   created_at;
-   updated_at;
-   completed_at.

## 9.10 `storage_reservations`

-   id;
-   owner_id;
-   node_id;
-   job_id;
-   reserved_bytes;
-   status;
-   expires_at;
-   created_at.

Reservation harus dibuat dan dilepas secara atomik. Job yang expired
harus direkonsiliasi dan reservation dilepas dengan aman.

## 9.11 `storage_usage`

-   id;
-   owner_id;
-   total_bytes;
-   file_count;
-   last_reconciled_at;
-   updated_at.

Boleh menggunakan materialized/aggregated data, tetapi nilai harus dapat
direkonsiliasi dari `storage_objects`.

## 9.12 `admin_audit_logs`

-   id;
-   actor_user_id;
-   action;
-   target_type;
-   target_id;
-   reason;
-   metadata_redacted;
-   request_id;
-   created_at.

Jangan memasukkan password, secret, token, signed URL, atau isi file ke
metadata audit.

## 9.13 `webhook_events`

-   id;
-   provider;
-   delivery_id unique;
-   event_type;
-   payload_hash;
-   processing_status;
-   received_at;
-   processed_at.

Simpan payload minimum yang diperlukan. Jangan menyimpan credential.

## 9.14 `account_deletion_jobs`

-   id;
-   user_id;
-   requested_at;
-   status;
-   completed_at;
-   failure_code.

Penghapusan akun harus mengoordinasikan Auth, database, Supabase
Storage, GitHub repository, dan audit/retention policy.

------------------------------------------------------------------------

# 10. RLS dan authorization model

## 10.1 Aturan umum

-   Enable RLS pada seluruh tabel di schema exposed.
-   Gunakan `auth.uid()` untuk identitas user yang sudah diautentikasi.
-   `TO authenticated` saja tidak cukup. Setiap policy harus memeriksa
    ownership atau membership.
-   Update policy wajib memiliki `USING` dan `WITH CHECK`.
-   Jangan memakai `user_metadata` sebagai sumber role/authorization.
-   Jangan mengandalkan client-side route guard.
-   Jangan membuat policy `USING (true)` untuk data privat.
-   Tabel secret, token hash, dan internal jobs harus berada di schema
    yang tidak diekspos atau hanya dapat diakses service/backend.
-   Jangan membuat `SECURITY DEFINER` function sembarangan. Jika
    benar-benar diperlukan, audit search_path, privilege, auth check,
    dan execute grants.

## 10.2 Matrix hak akses

  -------------------------------------------------------------------------
  Aksi                   Guest   User pemilik         Member          Admin
  ------------- -------------- -------------- -------------- --------------
  Lihat landing             Ya             Ya             Ya             Ya

  Lihat file             Tidak             Ya  Tidak kecuali   Tidak secara
  privat                                           dibagikan        default

  Edit file              Tidak             Ya         Sesuai   Tidak secara
                                                  permission        default

  Hapus file             Tidak             Ya         Sesuai   Tidak secara
                                                  permission        default

  Lihat                  Tidak             Ya         Sesuai Tidak otomatis
  repository                                      permission 
  private                                                    

  Push                   Tidak             Ya    write/admin Tidak otomatis
  repository                                                 

  Kelola                 Tidak          Tidak          Tidak             Ya
  storage node                                               

  Lihat total            Tidak  Hanya dirinya  Hanya dirinya             Ya
  penggunaan                                                 
  user                                                       

  Ubah role              Tidak          Tidak          Tidak          Super
                                                               admin/proses
                                                                     khusus

  Break-glass            Tidak          Tidak          Tidak     Khusus dan
  file access                                                       diaudit
  -------------------------------------------------------------------------

## 10.3 Authorization pada setiap request

Server harus: 1. memverifikasi token/session; 2. mengambil user ID dari
hasil verifikasi; 3. memeriksa status akun; 4. memuat role dari sumber
tepercaya; 5. memuat resource berdasarkan ID; 6. memeriksa owner atau
membership; 7. memeriksa permission untuk aksi; 8. memvalidasi semua
parameter; 9. melakukan operasi; 10. menulis audit untuk aksi sensitif.

Jangan pernah melakukan operasi berdasarkan `owner_id` yang dikirim
client.

------------------------------------------------------------------------

# 11. Keamanan anti-bypass parameter

Bagian ini wajib diperlakukan sebagai security requirement utama.

## 11.1 IDOR/BOLA prevention

Semua endpoint yang menerima: - `user_id`; - `owner_id`; - `file_id`; -
`folder_id`; - `repository_id`; - `node_id`; - `job_id`; - `token_id`;

harus memverifikasi bahwa resource tersebut boleh diakses oleh identitas
terautentikasi.

Contoh larangan:

``` text
POST /api/files/delete
{
  "file_id": "ID_MILIK_USER_LAIN",
  "owner_id": "ID_USER_LAIN"
}
```

Server tidak boleh mempercayai `owner_id`. Server harus mengambil file
berdasarkan `file_id`, lalu membandingkan `storage_objects.owner_id`
dengan user dari session yang diverifikasi.

## 11.2 Mass assignment prevention

Jangan menerima object request lalu menyimpannya langsung ke database.

Gunakan allowlist field untuk setiap endpoint. Field seperti ini tidak
boleh dapat diubah user biasa: - owner_id; - role; - account_status; -
node_id; - used_bytes; - capacity_bytes; - github_repository_id; -
token_hash; - created_at; - audit actor; - permission admin.

## 11.3 Parameter tampering

Validasi: - tipe data; - panjang; - format; - range; - enum; - UUID; -
URL; - path; - file size; - pagination; - sorting field; - filter field.

Gunakan allowlist sorting/filtering. Jangan memasukkan string client ke
SQL dinamis.

## 11.4 Path traversal

-   Jangan memakai nama file client sebagai object key mentah.
-   Generate object key acak/UUID.
-   Simpan original filename terpisah.
-   Normalisasi path.
-   Tolak `..`, absolute path, null byte, control characters, dan
    encoded traversal.
-   Jangan menganggap URL-encoding membuat path aman.
-   Pastikan operasi move/copy tidak keluar dari scope owner.
-   Untuk ZIP, terapkan aturan yang sama pada setiap entry.

## 11.5 SSRF

Storage node registration berisiko SSRF.

-   Hanya izinkan domain Supabase project yang valid.
-   HTTPS wajib.
-   Tolak localhost, loopback, link-local, private IP, multicast, dan
    cloud metadata IP.
-   Validasi DNS resolution dan redirect.
-   Jangan mengikuti redirect ke host yang tidak diizinkan.
-   Batasi outbound request dari server.
-   Jangan menerima URL arbitrary dari user untuk fetch file.

## 11.6 Race condition dan quota bypass

-   Reservasi kapasitas dilakukan atomik di database.
-   Gunakan transaction/locking yang sesuai.
-   Dua upload bersamaan tidak boleh mengalokasikan byte yang sama.
-   Jangan mengandalkan pemeriksaan kapasitas frontend.
-   Verifikasi ukuran aktual setelah upload.
-   Batasi jumlah upload concurrent sesuai proteksi layanan.
-   Job retry harus idempotent.
-   Jangan membuat duplikat metadata ketika retry.

## 11.7 Admin privilege escalation

-   Role admin tidak berasal dari request.
-   Role admin tidak berasal dari `user_metadata`.
-   Admin endpoint memverifikasi role server-side.
-   Perubahan role dicatat.
-   Super admin bootstrap tidak boleh tersedia sebagai endpoint publik.
-   Admin tidak dapat mengubah dirinya menjadi super admin melalui
    update profile.
-   Gunakan MFA/re-authentication untuk operasi sensitif.
-   Terapkan least privilege.

## 11.8 API abuse

-   Rate limit login, register, upload, download, token creation,
    repository creation, dan admin actions.
-   Validasi `Content-Length` bila tersedia, tetapi tetap hitung stream
    aktual.
-   Batasi body size.
-   Batasi timeout.
-   Cegah brute force.
-   Cegah enumeration username/email.
-   Terapkan CSRF protection jika memakai cookie session yang rentan
    CSRF.
-   CORS hanya untuk origin resmi.
-   Jangan menggunakan wildcard CORS dengan credential.
-   Tambahkan security headers.
-   Jangan membocorkan stack trace ke client.

------------------------------------------------------------------------

# 12. Keamanan file dan privasi

## 12.1 Upload pipeline

``` text
Client
  |
  v
Verify session
  |
  v
Authorize owner/action
  |
  v
Validate request and size
  |
  v
Reserve global capacity
  |
  v
Generate server-side object key
  |
  v
Upload to private storage node
  |
  v
Verify size/checksum
  |
  v
Persist metadata
  |
  v
Release/finalize reservation
  |
  v
Return safe metadata
```

## 12.2 File type validation

-   Jangan mempercayai extension.
-   Jangan mempercayai `Content-Type` dari browser.
-   Periksa signature/magic bytes jika format mendukung.
-   Simpan MIME hasil deteksi.
-   Tolak format berbahaya sesuai kebijakan.
-   Jangan mengeksekusi file upload.
-   File executable/script harus diperlakukan sebagai data.
-   SVG dan HTML harus diisolasi/sanitasi.

## 12.3 Private storage

-   Semua bucket file pengguna private.
-   Jangan membuat bucket public untuk kemudahan.
-   Download melalui endpoint yang memverifikasi owner/permission, atau
    signed URL berumur pendek setelah authorization.
-   Signed URL tidak boleh dicatat di log.
-   Jangan menaruh signed URL permanen di database.
-   Jangan mengirim secret key ke browser.
-   Gunakan object key acak dan metadata ownership.

## 12.4 Malware dan quarantine

Jika scanning tersedia: - file baru masuk status `pending_scan`; - file
terdeteksi berbahaya masuk `quarantined`; - file quarantine tidak dapat
didownload/dibuka; - admin hanya melihat metadata scan; - release dari
quarantine membutuhkan prosedur khusus dan audit.

Jika scanning belum tersedia, jangan mengklaim file sudah bebas malware.
Tampilkan status "belum dipindai" atau status yang akurat.

## 12.5 Download dan content disposition

-   Set `Content-Disposition: attachment` untuk file yang tidak aman
    ditampilkan inline.
-   Set `X-Content-Type-Options: nosniff`.
-   Gunakan MIME hasil deteksi.
-   HTML/SVG aktif tidak boleh dijalankan pada origin utama.
-   Terapkan CSP untuk preview sandbox.
-   Jangan menyisipkan nama file mentah ke header tanpa encoding yang
    aman.

## 12.6 Data integrity

-   Simpan checksum SHA-256 jika memungkinkan.
-   Verifikasi ukuran.
-   Gunakan retry idempotent.
-   Rekonsiliasi object storage dengan metadata.
-   Deteksi object yatim dan metadata yatim.
-   Jangan menghapus object sebelum metadata dan status operasi
    konsisten.
-   Backup database dan rencana recovery harus diuji.

------------------------------------------------------------------------

# 13. File deletion, trash, dan account deletion

## 13.1 Delete file

-   Soft delete terlebih dahulu.
-   File masuk Trash.
-   Pengguna dapat restore.
-   Permanent delete dilakukan setelah konfirmasi.
-   Background cleanup menghapus object fisik.
-   Jika delete fisik gagal, simpan status pending deletion dan retry.

## 13.2 Delete repository

-   Konfirmasi nama repository.
-   Re-authentication untuk tindakan sensitif.
-   Tampilkan dampak penghapusan.
-   Hapus melalui GitHub App.
-   Update mapping hanya setelah provider mengonfirmasi.
-   Jika provider gagal, pertahankan status deletion pending dan retry.
-   Audit event wajib.

## 13.3 Delete account

-   Minta re-authentication.
-   Jelaskan file dan repository yang akan terhapus.
-   Tawarkan export data bila memungkinkan.
-   Jalankan job asynchronous.
-   Revoke sessions/tokens.
-   Hapus atau transfer repository sesuai kebijakan yang dipilih.
-   Hapus file dan metadata sesuai retention policy.
-   Jangan menghapus audit legal/security yang wajib dipertahankan tanpa
    kebijakan yang jelas.
-   Catat hasil job tanpa menyimpan data rahasia.

------------------------------------------------------------------------

# 14. API contract

Semua API: - menggunakan HTTPS; - memerlukan session/token sesuai
kebutuhan; - mengembalikan format error konsisten; - menggunakan request
ID; - memvalidasi input server-side; - tidak mengembalikan secret; -
mempunyai rate limit.

## 14.1 Response format

Sukses:

``` json
{
  "ok": true,
  "data": {},
  "request_id": "uuid"
}
```

Gagal:

``` json
{
  "ok": false,
  "error": {
    "code": "INSUFFICIENT_GLOBAL_CAPACITY",
    "message": "Storage global tidak memiliki ruang yang cukup."
  },
  "request_id": "uuid"
}
```

Jangan mengirim stack trace, query SQL, secret, path internal, atau
credential ke client.

## 14.2 Endpoint yang direncanakan

### Authentication

-   `POST /api/auth/register`
-   `POST /api/auth/login`
-   `POST /api/auth/logout`
-   `POST /api/auth/username/check` --- respons tidak boleh membocorkan
    informasi sensitif
-   Supabase OAuth callback sesuai konfigurasi provider

### Files

-   `GET /api/files`
-   `POST /api/files/upload/init`
-   `POST /api/files/upload/complete`
-   `GET /api/files/:id`
-   `GET /api/files/:id/download`
-   `PATCH /api/files/:id`
-   `POST /api/files/:id/move`
-   `POST /api/files/:id/restore`
-   `DELETE /api/files/:id`
-   `POST /api/files/:id/permanent-delete`

### Folders

-   `GET /api/folders`
-   `POST /api/folders`
-   `PATCH /api/folders/:id`
-   `DELETE /api/folders/:id`

### ZIP

-   `POST /api/zip/inspect`
-   `POST /api/zip/extract`
-   `GET /api/jobs/:id`
-   `POST /api/jobs/:id/cancel`

### Repositories

-   `GET /api/repositories`
-   `POST /api/repositories`
-   `GET /api/repositories/:id`
-   `PATCH /api/repositories/:id`
-   `DELETE /api/repositories/:id`
-   `POST /api/repositories/:id/import-zip`
-   `GET /api/repositories/:id/readme`
-   `GET /api/repositories/:id/branches`
-   `GET /api/repositories/:id/commits`
-   `GET /api/repositories/:id/clone-info`

### Git tokens

-   `GET /api/git-tokens`
-   `POST /api/git-tokens`
-   `DELETE /api/git-tokens/:id`

### Admin

-   `GET /api/admin/overview`
-   `GET /api/admin/users`
-   `GET /api/admin/users/:id`
-   `POST /api/admin/users/:id/suspend`
-   `POST /api/admin/users/:id/unsuspend`
-   `GET /api/admin/storage/nodes`
-   `POST /api/admin/storage/nodes`
-   `POST /api/admin/storage/nodes/:id/test`
-   `PATCH /api/admin/storage/nodes/:id`
-   `POST /api/admin/storage/nodes/:id/drain`
-   `POST /api/admin/storage/nodes/:id/maintenance`
-   `GET /api/admin/storage/usage`
-   `POST /api/admin/storage/reconcile`
-   `GET /api/admin/audit-logs`

Semua endpoint admin harus memverifikasi role server-side. Endpoint yang
hanya berupa contoh kontrak belum boleh dianggap sudah aktif.

## 14.3 Git Smart HTTP

Git clone/push/pull harus memakai endpoint/provider GitHub yang
benar-benar mendukung Git Smart HTTP. Jangan membuat endpoint REST palsu
untuk menggantikan protokol Git.

Pilih salah satu implementasi yang telah diverifikasi: - clone URL
GitHub dengan credential flow GitHub yang aman dan terbatas; atau - Git
gateway yang memvalidasi MeUse Git token lalu meneruskan Git Smart HTTP
ke GitHub dengan installation token.

Jika memakai gateway: - streaming request/response; - dukung
`info/refs`, `git-upload-pack`, `git-receive-pack`; - validasi
repository mapping dan permission; - jangan buffer seluruh packfile ke
RAM; - jangan log credential; - uji clone, fetch, push, dan error
response dengan Git CLI asli.

------------------------------------------------------------------------

# 15. Storage Router detail

## 15.1 Abstraksi provider

Buat interface konseptual: - `healthCheck(node)` -
`upload(node, objectKey, stream, metadata)` -
`download(node, objectKey)` - `delete(node, objectKey)` -
`head(node, objectKey)` - `list(node, prefix)` bila diperlukan -
`createSignedUrl(node, objectKey, expiry)` bila aman dan didukung

Implementasi harus memakai API Supabase Storage resmi yang sesuai versi
SDK. Jangan mengasumsikan semua project memakai credential yang sama.

## 15.2 Upload consistency

Status file: - `upload_pending`; - `active`; - `quarantined`; -
`delete_pending`; - `deleted`; - `failed`.

Metadata tidak boleh menyatakan file aktif sebelum object berhasil
diverifikasi.

## 15.3 Download consistency

1.  Verifikasi session.
2.  Ambil metadata file.
3.  Verifikasi owner/membership.
4.  Pastikan object status active.
5.  Pastikan node sehat.
6.  Buat signed URL singkat atau stream melalui server.
7.  Catat audit minimal untuk aktivitas yang diperlukan.
8.  Jangan menyimpan signed URL jangka panjang.

## 15.4 Reconciliation

Job berkala: - hitung object aktif per node; - cocokkan ukuran object
dengan metadata; - hitung penggunaan per user; - hitung global usage; -
cari object tanpa metadata; - cari metadata tanpa object; - cari
reservation expired; - tandai node tidak konsisten; - jangan otomatis
menghapus data ambigu sebelum ada aturan recovery.

------------------------------------------------------------------------

# 16. ZIP processing detail

## 16.1 Job model

ZIP extraction adalah asynchronous job untuk file besar.

Status: - queued; - validating; - extracting; - uploading; -
committing; - completed; - failed; - cancelled.

## 16.2 Flow import ZIP ke repository

1.  Verifikasi user dan repository permission.
2.  Verifikasi ZIP berasal dari file milik user atau upload baru yang
    sah.
3.  Inspect archive.
4.  Tampilkan preview entry dan estimasi ukuran.
5.  Validasi traversal, symlink, jumlah file, ukuran, compression ratio,
    dan nesting.
6.  Buat job dan reserve kapasitas.
7.  Ekstrak ke temporary workspace.
8.  Validasi hasil.
9.  Upload hasil ke storage atau kirim ke proses Git import sesuai
    pilihan produk.
10. Untuk repository, buat commit import dengan author identity yang
    aman dan commit message yang disetujui pengguna.
11. Verifikasi commit/provider.
12. Update metadata dan job.
13. Bersihkan temporary workspace.
14. Lepaskan reservation yang tersisa.
15. Audit hasil.

Jangan mengeksekusi `npm install`, build script, shell script, atau file
hasil ZIP secara otomatis.

------------------------------------------------------------------------

# 17. Search, sorting, pagination, dan performance

-   Semua list menggunakan pagination server-side.
-   Batasi page size.
-   Gunakan cursor pagination untuk daftar besar.
-   Search dibatasi pada metadata yang dimiliki user.
-   Jangan melakukan full scan storage untuk setiap request.
-   Gunakan index untuk owner, created_at, normalized_name, repository
    owner, node/status.
-   Hindari N+1 query.
-   Gunakan cache hanya untuk data yang aman dan invalidasi setelah
    perubahan.
-   Jangan cache respons privat lintas user.
-   Tampilkan loading, empty, error, dan retry state.

------------------------------------------------------------------------

# 18. Observability dan error handling

## 18.1 Log

Log: - request ID; - endpoint/action; - user internal ID bila
diperlukan; - latency; - status; - error code; - node ID; - job ID.

Jangan log: - password; - access/refresh token; - Git token; - GitHub
installation token; - Supabase secret; - signed URL; - file content; -
private key.

## 18.2 Error codes

Contoh: - `UNAUTHENTICATED`; - `FORBIDDEN`; - `RESOURCE_NOT_FOUND`; -
`VALIDATION_FAILED`; - `RATE_LIMITED`; -
`INSUFFICIENT_GLOBAL_CAPACITY`; - `STORAGE_NODE_UNAVAILABLE`; -
`UPLOAD_FAILED`; - `CHECKSUM_MISMATCH`; - `ZIP_INVALID`; -
`ZIP_LIMIT_EXCEEDED`; - `REPOSITORY_PROVIDER_ERROR`; -
`GITHUB_RATE_LIMITED`; - `JOB_NOT_FOUND`; - `ACCOUNT_SUSPENDED`.

Jangan membedakan "file milik user lain" dan "file tidak ada" bila hal
itu memungkinkan enumeration. Gunakan respons generik yang sesuai.

------------------------------------------------------------------------

# 19. Backup, recovery, dan availability

-   Backup database utama secara berkala.
-   Pastikan mekanisme backup sesuai paket Supabase yang digunakan.
-   Uji restore, bukan hanya mengaktifkan backup.
-   Metadata backup dan object backup harus mempunyai strategi yang
    saling konsisten.
-   GitHub menjadi sumber kebenaran Git, tetapi mapping repository MeUse
    tetap perlu backup.
-   Simpan konfigurasi node dan secret secara aman.
-   Uji kehilangan satu storage node.
-   Uji GitHub API unavailable.
-   Uji Supabase Primary unavailable.
-   Tampilkan status degraded dengan benar.
-   Jangan menerima upload jika tidak dapat menjamin metadata dan object
    konsisten.
-   Rencanakan export data pengguna.

------------------------------------------------------------------------

# 20. Deployment

## 20.1 Supabase Primary

Konfigurasi: - Auth providers; - Google OAuth; - database schema; -
RLS; - indexes; - private schemas; - storage metadata; - database
functions hanya bila diperlukan dan diaudit.

## 20.2 Supabase Storage Nodes

Untuk setiap project: - project URL; - bucket private; - server-side
credential; - capacity allocation; - health check; - test
upload/download/delete; - node status.

Jangan menambahkan node sebelum test lulus.

## 20.3 GitHub

-   Buat GitHub Organization khusus MeUse bila sesuai.
-   Daftarkan GitHub App.
-   Atur webhook.
-   Atur callback URL.
-   Beri permission minimum.
-   Simpan App ID, private key, installation ID, dan webhook secret
    sebagai secret server-side.
-   Uji create/read/push/delete repository.

## 20.4 Vercel

-   Hubungkan GitHub repository project MeUse.
-   Konfigurasi production, preview, dan development environment secara
    terpisah.
-   Secret hanya berada pada environment server.
-   Jangan memakai prefix environment variable publik untuk secret.
-   Batasi production deployment sesuai workflow.
-   Aktifkan HTTPS dan domain resmi.
-   Periksa logs dan deployment status.
-   Jangan mengandalkan fungsi serverless untuk pekerjaan ZIP panjang
    tanpa memastikan batas runtime, memory, dan body size.

## 20.5 Environment variables

Nama contoh, bukan nilai:

``` text
VITE_SUPABASE_URL=
VITE_SUPABASE_PUBLISHABLE_KEY=

SUPABASE_PRIMARY_URL=
SUPABASE_PRIMARY_SECRET_KEY=

GITHUB_APP_ID=
GITHUB_APP_PRIVATE_KEY=
GITHUB_APP_INSTALLATION_ID=
GITHUB_WEBHOOK_SECRET=

MEUSE_GIT_TOKEN_PEPPER=
MEUSE_ENCRYPTION_KEY_REFERENCE=

APP_BASE_URL=
ALLOWED_ORIGINS=
```

Aturan: - `VITE_` hanya untuk nilai yang memang aman dipublikasikan. -
Jangan pernah memberi prefix publik kepada secret. - Jangan memasukkan
secret ke source code atau Git. - Jangan mengirim secret ke client. -
Rotasi secret harus didukung. - Pisahkan environment development dan
production. - Jangan menyalin credential production ke preview
deployment.

------------------------------------------------------------------------

# 21. Pengujian wajib

## 21.1 Authentication

-   register valid;
-   username duplikat;
-   email duplikat;
-   password kurang dari 8 karakter;
-   login username valid;
-   login password salah;
-   Google OAuth;
-   session expired;
-   logout;
-   brute-force rate limit;
-   username enumeration.

## 21.2 IDOR dan authorization

-   User A mencoba membaca file User B;
-   User A mencoba menghapus file User B;
-   User A mengganti `owner_id` di request;
-   User A mengganti `node_id`;
-   User A mengganti `repository_id`;
-   member read mencoba push;
-   user biasa memanggil endpoint admin;
-   user mencoba mengubah role;
-   user mencoba mengakses signed URL milik user lain.

Semua harus ditolak tanpa membocorkan data.

## 21.3 Storage

-   upload normal;
-   upload ukuran nol;
-   upload melewati limit operasi;
-   upload bersamaan;
-   node penuh;
-   node offline;
-   node degraded;
-   reservation expired;
-   upload berhasil tetapi metadata gagal;
-   delete gagal;
-   checksum mismatch;
-   reconciliation menemukan object yatim.

## 21.4 ZIP

-   ZIP normal;
-   ZIP corrupt;
-   ZIP dengan `../`;
-   ZIP absolute path;
-   ZIP symlink;
-   ZIP dengan ribuan entry;
-   ZIP bomb;
-   nested ZIP;
-   nama file aneh;
-   pembatalan job;
-   job retry;
-   file hasil ekstraksi tidak pernah dieksekusi.

## 21.5 GitHub

-   create repository;
-   private repository;
-   clone;
-   fetch;
-   pull;
-   push;
-   commit;
-   branch;
-   tag;
-   token expired;
-   token revoked;
-   token scope tidak cukup;
-   repository bukan milik user;
-   GitHub API rate limit;
-   webhook signature invalid;
-   duplicate webhook delivery.

## 21.6 Admin

-   admin dapat melihat total usage semua user;
-   user biasa tidak dapat melihat usage user lain;
-   admin tidak dapat melihat password/token;
-   admin tidak melihat file privat secara default;
-   add node dengan URL palsu;
-   SSRF attempt;
-   secret tidak muncul di response;
-   node drain tidak menghilangkan file;
-   semua tindakan sensitif tercatat.

## 21.7 UI

-   Android viewport kecil;
-   desktop;
-   keyboard navigation;
-   loading/empty/error state;
-   upload progress;
-   ZIP progress;
-   README rendering;
-   preview HTML terisolasi;
-   aksesibilitas dan kontras.

------------------------------------------------------------------------

# 22. Acceptance criteria

MeUse dinyatakan layak rilis hanya jika seluruh kondisi berikut
terpenuhi.

### Produk

-   [ ] Landing page menjelaskan MeUse.
-   [ ] Login Google berfungsi.
-   [ ] Login username/password berfungsi.
-   [ ] Register berfungsi.
-   [ ] Dashboard menampilkan data akun sendiri.
-   [ ] File Manager berfungsi.
-   [ ] Preview dan editor berfungsi.
-   [ ] ZIP Open dan Extract berfungsi.
-   [ ] README Markdown preview menyerupai pengalaman GitHub.
-   [ ] Repository CRUD berfungsi.
-   [ ] Git clone/push/pull asli berfungsi.
-   [ ] Admin dapat melihat total pemakaian setiap user.
-   [ ] Admin dapat mengelola storage nodes.
-   [ ] Tidak ada kuota storage tetap per user selama global capacity
    tersedia.

### Infrastruktur

-   [ ] Supabase Primary aktif.
-   [ ] Storage Router dapat memilih node.
-   [ ] Reservation kapasitas atomik.
-   [ ] Reconciliation berjalan.
-   [ ] GitHub App terhubung.
-   [ ] GitHub repository mapping konsisten.
-   [ ] Vercel production deployment berhasil.
-   [ ] Secret tidak bocor ke frontend.

### Keamanan

-   [ ] RLS aktif pada seluruh tabel exposed.
-   [ ] IDOR/BOLA test lulus.
-   [ ] Mass assignment test lulus.
-   [ ] Admin privilege escalation test lulus.
-   [ ] SSRF test lulus.
-   [ ] Path traversal test lulus.
-   [ ] ZIP bomb limits aktif.
-   [ ] File preview terisolasi.
-   [ ] Private bucket aktif.
-   [ ] Token disimpan sebagai hash.
-   [ ] Audit log untuk operasi sensitif aktif.
-   [ ] Backup dan restore diuji.

------------------------------------------------------------------------

# 23. Urutan implementasi yang tidak boleh dilompati

1.  Audit project Lovable yang sudah ada. Pertahankan UI dan data yang
    berfungsi.
2.  Verifikasi Supabase Primary dan konfigurasi Auth.
3.  Buat schema database, indexes, constraints, RLS, dan role system.
4.  Buat backend authorization helper dan audit logging.
5.  Implementasikan Storage Router dengan satu node terlebih dahulu.
6.  Uji upload, download, delete, reservation, dan reconciliation.
7.  Tambahkan Storage Node kedua dan uji failover.
8.  Implementasikan ZIP inspect/extract worker dan proteksi arsip.
9.  Buat GitHub App dan repository provisioning.
10. Implementasikan Git token dan Git Smart HTTP/credential flow.
11. Uji clone, push, pull, branch, commit, dan webhook.
12. Implementasikan Repository UI dan README preview.
13. Implementasikan Admin Dashboard dan User Usage Detail.
14. Tambahkan monitoring, backup, recovery, dan pengujian keamanan.
15. Rilis bertahap setelah seluruh acceptance criteria lulus.

Jangan mulai dengan membuat seluruh halaman UI yang terhubung ke mock
data lalu menganggap sistem selesai. Bangun fondasi keamanan dan data
terlebih dahulu.

------------------------------------------------------------------------

# 24. Keputusan yang sudah final

  Keputusan                              Nilai
  -------------------------------------- -----------------------------------------------------
  Nama                                   MeUse / UseCloud
  Frontend platform                      Lovable
  Hosting                                Vercel
  Database                               Supabase
  Authentication                         Supabase Auth
  Google login                           Ya
  Username/password                      Ya
  Git provider                           GitHub
  Git operations                         Full Git
  ZIP                                    Hybrid: open + extract
  README                                 GitHub-like Markdown preview
  Storage                                Multiple Supabase projects
  Storage routing                        Server-side
  User storage quota                     Tidak ada batas tetap per akun
  Capacity limit                         Batas global sesuai kapasitas node aktif
  Admin user overview                    Ya
  Admin per-user usage                   Ya
  Admin storage management               Ya
  Admin access to private file content   Tidak secara default
  Security                               RLS + server authorization + anti-IDOR/BOLA + audit
  Dokumentasi proyek                     Satu file `project.md`
  Folder dokumentasi tambahan            Tidak

------------------------------------------------------------------------

# 25. Instruksi terakhir untuk AI implementer

Bertindak sebagai senior full-stack engineer, database architect, GitHub
integration engineer, dan application security engineer.

Implementasikan MeUse berdasarkan dokumen ini dengan urutan yang
ditentukan. Prioritaskan keamanan data dan konsistensi penyimpanan
dibanding kecepatan membuat UI.

Jangan: - membuat fitur palsu; - menggunakan mock data pada
production; - mengabaikan RLS; - mengekspos secret; - mempercayai
parameter ownership dari client; - memberikan akses admin tanpa
otorisasi server; - menghapus data tanpa konfirmasi dan recovery plan; -
menyebut storage unlimited; - mengganti GitHub dengan Git server lain; -
menganggap ZIP import sebagai Git commit tanpa proses commit yang nyata.

Jika suatu fitur belum dapat diimplementasikan karena keterbatasan
provider atau runtime, jelaskan keterbatasannya, pertahankan kontrak
keamanan, dan jangan menggantinya dengan simulasi.

Setiap tahap harus menghasilkan: 1. implementasi nyata; 2. daftar file
yang diubah; 3. migration/schema yang diterapkan; 4. pengujian yang
dijalankan; 5. hasil pengujian; 6. risiko atau pekerjaan yang belum
selesai.

**Tujuan akhir: MeUse adalah cloud storage dan Git platform yang
benar-benar berfungsi, aman terhadap manipulasi request, memiliki
kapasitas global lintas project, dan memberikan kontrol administratif
tanpa mengorbankan privasi pengguna.**
