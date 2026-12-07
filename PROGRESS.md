# PROGRESS — Portal Belajar Sains Data (Versi Situs Statis)

## Status Saat Ini: Teruji Penuh & Siap Deploy

### Yang Sudah Selesai
1. **Konversi ke Arsitektur Statis Murni**:
   - Menghapus `server.py`, `MULAI_PORTAL.bat`, folder `hasil_sesi/`, serta seluruh panggilan endpoint `/api/*` di `app.js`.
   - Memindahkan arsip Markdown soal & modul ke luar folder deploy (`../arsip-bank-soal-md/`) sehingga folder `portal-belajar-sains-data/` hanya berisi aset web statis siap unggah.
   - Menempatkan `index.html` (termasuk inline SVG favicon bebas 404) dan `.nojekyll` di root folder dengan seluruh aset menggunakan **path relatif** (`styles.css`, `app.js`, `data/courses_index.json`, `data/courses/*.json`).
2. **Konten Belajar Lengkap (13 Mata Kuliah — Semester 1 & 3)**:
   - **Modul Baca Efisien** per bab (`Sesi 1–8` + `Tambahan UAS`), **Cheat Sheet Rumus**, **Tambahan Potensial UAS**, dan **Flashcard Cepat**.
   - **1.950 Soal Pilihan Ganda** (`150` soal per mata kuliah dalam 3 tahap: Tahap 1 [1–50], Tahap 2 [51–100], Tahap 3 [101–150 HOTS], urut per bab, prioritas UAS, 0 duplikat).
   - **650 Lab Praktek** (`50` lab per mata kuliah):
     - **394 lab Python interaktif** (Python standar, `numpy`, `pandas`) berjalan di browser via **Pyodide v0.26.4**.
     - **96 lab Python lanjut** (`scipy`, `scikit-learn`, `matplotlib`) ditandai jelas sebagai **Contoh Baca-Saja** lengkap dengan kode solusi, pengujian, serta output referensi terverifikasi.
     - **160 lab Analisis Kasus** dengan evaluasi rubrik kata kunci di browser.
3. **Live Coding Pyodide (Lazy Loading)**:
   - Runtime **Pyodide v0.26.4** dimuat dari CDN hanya saat tombol jalankan / sandbox digunakan.
   - Paket `numpy` dan `pandas` dimuat secara *lazy* hanya ketika kode membutuhkannya.
4. **Penyimpanan & Ekspor Sisi Browser**:
   - Skor, jawaban, soal salah, status bab paham, catatan pribadi, progres lab, dan riwayat laporan tersimpan di `localStorage`.
   - Ekspor laporan diagnostik sesi ke file `.md` menggunakan `Blob` + `download` langsung di browser.
5. **Privasi, Keamanan & Dokumentasi Deploy**:
   - Pembersihan nama mahasiswa, NIM, inisial pemilik, path lokal pribadi, dan referensi server lokal di seluruh berkas folder portal.
   - Menambahkan `README.md` berisi panduan uji lokal (`python -m http.server`) serta langkah deploy ke **GitHub Pages** dan **Netlify**.
6. **Hasil Pengujian Langsung via `python -m http.server 8000` + Chrome (Versi Statis Awal)**:
   - Seluruh 13 JSON dimuat (`HTTP 200`), filter Semester 1 (6) & Semester 3 (7) akurat.
   - Modul baca, KaTeX, Cheat Sheet, Flashcard, dan tanda sudah paham berfungsi dan tersimpan.
   - Simulasi soal Tahap 1–3, koreksi langsung, pembahasan, update skor, dan persistensi `localStorage` setelah reload berjalan normal.
   - Live coding Pyodide v0.26.4 (stdlib Python pada ALPROG Lab #1 & #2 dan lazy loading `numpy` pada Kalkulus Lab #24) lulus uji otomatis di browser, dan contoh baca-saja (`scipy` pada Statistika Lab #5) tampil jelas.
   - Ekspor laporan diagnostik `.md` (`Blob` download + riwayat `localStorage`) berjalan di sisi browser.
   - Perbaikan minor pasca-uji: penambahan inline SVG favicon, pembaruan langsung badge `#lab-detail-status` saat lab lulus, dan penambahan `aria-label` aksesibilitas.
7. **Konversi ke PWA Siap Pasang di Subpath GitHub Pages (`/portal-belajar/`)**:
   - Menambahkan `manifest.json` dengan seluruh path relatif (`start_url: "./"`, `scope: "./"`, `display: "standalone"`, `orientation: "portrait"`, `theme_color` & `background_color` `#0b1020`, `lang: "id"`, ikon `192x192` & `512x512` untuk `any` dan `maskable`).
   - Membuat ikon PNG `icons/icon-192.png` dan `icons/icon-512.png` (desain `"SD"` putih di atas gradasi utama portal).
   - Menambahkan Service Worker `sw.js` (`portal-v1`, `skipWaiting()`, `clients.claim()`, pembersihan cache lama saat `activate`, precache 21 berkas lokal termasuk seluruh `data/`, strategi *cache-first* lokal dan *stale-while-revalidate* untuk CDN).
   - Memperbarui `index.html`, `styles.css`, dan `app.js` untuk registrasi `sw.js`, `<link rel="manifest">`, `<meta name="theme-color">`, `<link rel="apple-touch-icon">`, tombol `Pasang Aplikasi` (`beforeinstallprompt`), dan indikator `Mode Offline` (`navigator.onLine`).
   - Tidak ada perubahan apa pun pada isi folder `data/`.
   - **Hasil Uji PWA di Chrome (`http://localhost:8000`)**:
     - `0` error dan `0` warning di konsol (seluruh 27 request pada halaman utama `200`/`304`, termasuk `manifest.json`, `icons/icon-192.png`, `icons/icon-512.png`, dan `sw.js`).
     - Event `beforeinstallprompt` tertangkap dan menampilkan tombol **`📲 Pasang Aplikasi`** di topbar.
     - Indikator **`📴 Mode Offline`** langsung tampil saat koneksi berubah offline.
     - Saat halaman di-*reload* penuh dalam mode **DevTools Offline**, seluruh 27 aset (termasuk 13 JSON mata kuliah dan aset CDN Google Fonts, KaTeX, serta Marked.js) berhasil dimuat **`200 OK`** langsung dari cache `sw.js` (`portal-v1` dan `portal-runtime-v1`).
8. **Redesign Tema Pastel Kalem, Mobile-First & Gamifikasi Ringan (`portal-v4`)**:
   - **Palet & Tipografi**: Tema terang krem `#FAF6EF` + kartu putih lembut (`#FFFFFF`), aksen *sage green* (`#B7D3C0`), lavender (`#D5C8F0`), *peach* (`#FFD9C7`), dan *baby blue* (`#CFE3F5`), teks utama `#33324A` / sekunder `#5E5D75` (kontras >= 4.5:1), sudut membulat `16–24px`, tipografi **Plus Jakarta Sans** & **JetBrains Mono**, font dasar `16px`. Tersedia **Mode Gelap Pastel (`#1F1D2E`)** yang mengikuti preferensi sistem secara default dan dapat diganti via tombol topbar atau menu `Pengaturan` (`localStorage`).
   - **Identitas Visual & Dashboard**: Tiap dari 13 mata kuliah memiliki warna pastel dan emoji khas sendiri di kartu, badge semester, dan dua progress bar (persen bab selesai dan persen soal benar), dilengkapi dekorasi gelombang SVG pada hero dashboard dan menghormati `prefers-reduced-motion`.
   - **Navigasi Mobile-First & Halaman Soal Fokus**: Sidebar pada layar lebar dan *bottom navigation* 5 menu (`Beranda`, `Belajar`, `Latihan`, `Statistik`, `Pengaturan`) pada HP; halaman soal menampilkan **satu soal per layar**, opsi jawaban berbentuk kartu besar, pembahasan buka-tutup (`<details>`), *skeleton loading*, *empty state*, serta blok kode dan konsol output Pyodide bernuansa pastel lembut yang jelas dibaca di mode terang maupun gelap.
   - **Gamifikasi Ringan (`localStorage`)**: Pencatatan *streak* harian, **XP** (paham bab, soal benar, lab lulus), lencana pencapaian di halaman `Statistik`, serta animasi konfeti halus saat menyelesaikan suatu tahap/bab.
   - **Aset PWA Pastel**: Pembaruan `manifest.json` (`theme_color` & `background_color` `#FAF6EF`), pembuatan ulang `icons/icon-192.png` dan `icons/icon-512.png` bergaya gradien *sage*–lavender, dan kenaikan versi cache `sw.js` (dari `portal-v1` ke `portal-v2` hingga `portal-v4` pasca perbaikan UI/CSS, tetap *precache* 21 berkas lokal dan seluruh path relatif). Tidak ada file di dalam `data/` yang diubah.
   - **Hasil Uji Desktop (`1280x800`) & Mobile (`390x844`) di Chrome (`http://localhost:8000`)**:
     - `node --check app.js` dan `node --check sw.js` lulus; `verify_pwa.py` memverifikasi 21 target precache dan `manifest.json`; `0` error konsol dan `0` issue Chromium pada hard reload dan normal reload dengan Service Worker `portal-v4`.
     - Teruji di Desktop & Mobile `390x844`: `Beranda` (kartu matkul & filter semester), `Belajar` (modul bab, `Tandai Paham` +20 XP, `Tambahan UAS`, `Flashcard`), `Latihan` (kunjungan langsung mengisi dropdown tahap/bab, 1 soal per layar, umpan balik mint/pink + XP, drawer `#quiz-navigator-drawer` buka-tutup, `Lab Praktek & Pyodide`), `Statistik` (lencana, ekspor `.md`), `Pengaturan` (toggle tema Terang/Gelap/Sistem & status PWA `Aktif (portal-v4 siap offline)`), tanpa *horizontal overflow* di `390x844` serta chip `Sem 1` rapi satu baris.

9. **Penambahan 5 Fitur Belajar Interaktif & Pembaruan Cache (`portal-v5`)**:
   - **Flashcard Poin Inti & Spaced Repetition**: Flashcard dibentuk dari tiap butir `summary_points` per bab dengan penanda **Belum Hafal** / **Sudah Hafal (+5 XP)** dan filter deck (`Semua Poin Inti`, `Hanya Belum Hafal`, `Sudah Hafal`); kartu yang belum hafal diprioritaskan di antrean dan disisipkan kembali lebih sering agar cepat terkuasai (`prog.flashcards` di `localStorage`).
   - **4 Mode Soal**: **Latihan per Bab**, **Latihan Acak** (+ tombol acak ulang), **Remedial (Soal Salah)**, dan **Simulasi UAS** dengan **Jumlah Soal** (`10`, `20`, `30`, `50`, `Semua`) & **Durasi Timer** (`15`, `30`, `60`, `90` Menit) yang dapat diatur, sementara koreksi dan `<details>` pembahasan baru terbuka setelah `Selesaikan & Koreksi` atau timer habis.
   - **Bookmark Soal & Catatan Pribadi per Bab/Soal**: Tombol **Bookmark (`B`)** + filter status `🔖 Di-bookmark` + penanda grid soal, serta kolom **Catatan Pribadi Soal** (`prog.questionNotes`) mendampingi **Catatan Pribadi Bab** (`prog.notes`) dengan *autosave* ke `localStorage`.
   - **Pencarian Global dengan Hasil Disorot**: Tombol **Cari (`Ctrl+K`)** di topbar mencari lintas **13 mata kuliah** (`Modul & Istilah`, `Tambahan UAS`, `Bank Soal`, serta `Catatan & Bookmark`), menyorot kata cocok dengan `<mark class="search-hl">` di daftar hasil maupun langsung di dalam modul/soal saat dibuka.
   - **Lanjut dari Posisi Terakhir**: Menyimpan posisi aktif (`__lastPosition` dan `prog.lastState` per mata kuliah: `section`, tab, indeks bab/lab, tahap, mode, dan `qKey`), menampilkannya pada tombol **Lanjut** di Beranda dan memulihkan langsung posisi tersebut.
   - **Service Worker `portal-v5`**: Versi cache [sw.js](sw.js) dinaikkan ke `portal-v5` / `portal-runtime-v5` tanpa mengubah satu pun file di folder `data/`.
   - **Hasil Uji Desktop (`1280x800`) & Mobile (`390x844`) di Chrome (`http://localhost:8000`)**:
     - `node --check app.js` dan `node --check sw.js` lulus; `verify_pwa.py` memverifikasi 21 target precache dan `manifest.json`; `git status -s -- data/` bersih.
     - Chrome QA mengonfirmasi `Aktif (portal-v5 siap offline)`, `0` error konsol & `0` issue Chromium, antrean flashcard pengulangan berjarak (`44` → `45` kartu saat ditandai Belum Hafal, `+5 XP` & persistensi `Hafal: 1/44`), seluruh 4 mode soal (`Acak`, `Remedial`, `Simulasi UAS` `10 Soal`/`15 Menit` menyembunyikan pembahasan hingga selesai lalu membuka koreksi & banner skor), bookmark + catatan soal/bab bertahan setelah reload, pencarian global `"Bayes"` menyorot `<mark>` di daftar maupun isi modul `Statistika — Sesi 2`, tombol `▶ Lanjut` memulihkan posisi tepat ke bab/soal terakhir, serta layout Mobile `390x844` bebas overflow.

10. **Penambahan 5 Fitur Analitik, Rekomendasi, Cadangan JSON & Pengingat Harian (`portal-v6`)**:
    - **Halaman Statistik Lengkap (Grafik SVG Sendiri)**: Dua grafik batang SVG *inline* ringan (`#chart-courses-svg` untuk seluruh 13 mata kuliah dan `#chart-chapters-svg` per bab dengan garis batas target `80%`), kartu **Target Harian** (`10`–`50`/hari, tersimpan di `localStorage`), **Topik Terlemah** (`remedial_section` terbanyak salah), **Streak**, dan **Riwayat Sesi** (`__studySessions` + laporan tersimpan).
    - **Rekomendasi Belajar Terurut (`computeReviewPriorities`)**: Daftar **Bab yang Harus Diulang** diurutkan berdasarkan jumlah jawaban salah, jarak akurasi di bawah `80%`, bobot prioritas UAS, dan status paham, lengkap dengan subtopik lemah serta tombol **📖 Buka Modul** dan **🔁 Remedial Bab Ini**.
    - **Ekspor Laporan Sesi `.md` Ditingkatkan (`buildDiagnosticMarkdown`)**: Memuat ringkasan target harian & streak, **Urutan Prioritas Topik & Bab yang Harus Diulang** beserta subtopiknya, **Bagian yang Belum Ditandai Paham**, serta **Topik Terlemah & Daftar Soal Salah** beserta catatan pribadi soal.
    - **Ekspor & Impor Cadangan Progres JSON**: Penambahan tombol **⬆ Impor Cadangan (.json)** (`#btn-import-backup-json` + `#input-import-backup-json`) melengkapi ekspor terstruktur `schema_version: 2` (`theme_pref` + seluruh `progress`), dengan validasi JSON sebelum memulihkan ke `localStorage`.
    - **Banner Pengingat Dalam Aplikasi (`#daily-reminder-banner`)**: Menampilkan pengingat *"Belum belajar hari ini"* dengan target harian dan streak saat aktivitas hari ini masih `0`, tombol **▶ Mulai Belajar** serta **Nanti**, dan otomatis tersembunyi setelah aktivitas belajar pertama hari ini tercatat.
    - **Service Worker `portal-v6`**: Versi cache [sw.js](sw.js) dinaikkan ke `portal-v6` / `portal-runtime-v6` tanpa mengubah apa pun di dalam folder `data/`.
    - **Hasil Uji (`http://localhost:8000` Desktop `1280x800` & Mobile `390x844`)**:
      - `node --check app.js`, `node --check sw.js`, dan `verify_pwa.py` (21 aset precache & `manifest.json`) lulus; `git status -s -- data/` bersih.
      - Node CLI mengonfirmasi file ekspor `cadangan_progres_portal_2026-11-23.json` berisi `app: portal-belajar-sains-data`, `schema_version: 2`, `theme: light`, `xp: 90`, `dailyTarget: 20`, `sessions: 1`, `reports: 2`, dan 13 mata kuliah.
      - Chrome QA mengonfirmasi `Aktif (portal-v6 siap offline)`, `0` error konsol & `0` issue Chromium, banner *"Belum belajar hari ini"* tampil saat aktivitas `0` lalu menghilang otomatis begitu 1 aktivitas dilakukan, 2 grafik SVG kustom, target harian `20/hari` persisten, topik terlemah, urutan rekomendasi `#1`–`#8` + tombol `🔁 Remedial Bab Ini`, riwayat sesi, pratinjau & unduhan `.md` berisi urutan topik/bab belum dipahami, ekspor JSON berhasil, serta tampilan Mobile `390x844` bebas overflow halaman. *(Catatan: simulasi unggah file via `upload_file` Chrome DevTools MCP ke `#input-import-backup-json` ditolak oleh kebijakan workspace root server MCP, sehingga alur unggah dialog file browser belum dijalankan otomatis di Chrome).*

11. **Penambahan 5 Fitur Alat Belajar, Mode Fokus & Pengaturan Lengkap (`portal-v8`)**:
    - **Pomodoro Timer 25/5 Menit (`#pomodoro-modal`)**: Dapat dibuka dari sidebar, topbar, maupun bilah Mode Fokus; mendukung fase **Fokus 25m** dan **Istirahat 5m**, **Mulai / Jeda**, **Reset**, **Ganti Fase**, badge hitung mundur langsung di navigasi, bunyi lembut Web Audio saat selesai, serta pencatatan jumlah sesi fokus harian di `localStorage`.
    - **Kalkulator Ilmiah Sederhana (`#calc-modal`)**: Keypad grid 5 kolom Pastel Kalem dengan operasi dasar (`+`, `−`, `×`, `÷`, `^`, `( )`, `1/x`), fungsi ilmiah (`sin`, `cos`, `tan`, `√`, `ln`, `log₁₀`, `n!`, `|x|`, `π`, `e`, `ANS`), pengalih sudut `DEG`/`RAD`, evaluator ekspresi aman tanpa library eksternal, serta 6 riwayat hitungan yang dapat diklik ulang.
    - **Lembar Rumus Cepat per Matkul (`#quick-formula-modal`)**: Tombol **📌 Rumus** di navigasi membuka ringkasan rumus/sintaks & jebakan UAS lintas seluruh 13 mata kuliah dari halaman mana pun tanpa meninggalkan soal/halaman yang sedang dikerjakan, lengkap dengan pemilih matkul, filter kata kunci, dan rendering **KaTeX**.
    - **Mode Fokus (`body.focus-mode`)**: Tombol **🧘 Mode Fokus** di `Latihan → Simulasi Soal` menyembunyikan sidebar, topbar, *bottom navigation*, filter kontrol soal, dekorasi SVG hero, pengingat harian, dan pintasan papan ketik agar bebas gangguan, menyisakan bilah ringkas `#focus-mode-bar` (akses cepat Pomodoro/Kalkulator/Rumus & **✕ Keluar Mode Fokus**, atau `Escape`).
    - **Pengaturan Lengkap**: Pilihan **Ukuran Font** (`14px`, `16px`, `18px`, `20px` via `--base-font-size` di `localStorage`), **Tema** (`system`/`light`/`dark`), **Reset Semua Progres dengan konfirmasi inline** (`#reset-confirm-box`), serta kartu **Tentang & Versi Aplikasi** (`v2.4.0 (Pastel Kalem PWA)`, cache `portal-v8`, cakupan materi, dan ukuran penyimpanan `localStorage`).
    - **Service Worker `portal-v8`**: Versi cache [sw.js](sw.js) dinaikkan ke `portal-v8` / `portal-runtime-v8` (awal `portal-v7`, lalu `portal-v8` setelah perbaikan `.topbar` mobile 2 baris) tanpa mengubah folder `data/`.
    - **Hasil Uji (`http://localhost:8000` Desktop `1280x800` & Mobile `390x844`)**:
      - `node --check app.js`, `node --check sw.js`, dan `verify_pwa.py` (21 target precache & `manifest.json`) lulus; `git status -s -- data/` bersih.
      - Chrome QA mengonfirmasi `Aktif (portal-v8 siap offline)` & `Cache Service Worker: portal-v8`, `0` error konsol & `0` issue Chromium, countdown Pomodoro 25/5 berjalan *live* di navigasi + tukar fase, Kalkulator ilmiah (`sqrt(144)=12`, `sin(30)=0.5`, `ANS+2=2.5`, riwayat), Lembar Rumus Cepat dari halaman `Latihan` dengan filter `"turunan"` KaTeX, Mode Fokus menyembunyikan seluruh navigasi & dekorasi dan kembali normal saat keluar, persistensi font `Besar (18px)` setelah reload, konfirmasi inline reset progres (`Batal` & `Ya, Hapus Semua`), serta tata letak `.topbar` 2 baris pada Mobile `390x844` tanpa tumpang tindih atau *horizontal overflow*.

12. **Visualisasi Eksak, Database Visual, 130 Soal Baru Micro-Drill & Mode Baca–Tes / Rollover 15 Menit (`portal-v12`)**:
    - **Pengayaan Database JSON (`data/courses/*.json`)**: Menambahkan **`130` soal baru *micro-drill*** (10 konteks & soal baru per matkul untuk seluruh 13 mata kuliah, `0` duplikat dengan 1.950 bank soal lama, total kini **`2.080` soal**), di mana **`71` item** secara khusus mengulas sudut potensial UAS / BMP yang belum banyak terulas. Setiap soal baru dilengkapi **`option_feedback` 4 opsi** yang menjelaskan alasan eksak mengapa tiap opsi **Benar**, **Kurang Benar (Hampir Tepat)**, atau **Salah**, plus `key_takeaway` dan spesifikasi visual terstruktur.
    - **Mesin Visualisasi Eksak & Database Visual**: Penambahan **`13` peta konsep visual matkul** (`visual_overview`) dan **`130` diagram konteks** (`flow`, `hierarchy`, `compare`, `matrix`, `scale`, serta `curve` SVG eksak: Normal, Skew Left/Right, Chi-Square, Tangent, Overfit, ROC) tanpa library eksternal, serta panel **🗂️ Database Visual** di Beranda dan tombol aksi cepat (`📖 Modul`, `⚡ Sprint 15m`, `📝 Soal`) di setiap kartu matkul.
    - **Mode Baca 1 Konteks → Tes Cepat → Ulas Soal Terdahulu & Rollover 15 Menit (`#subtab-sprint`)**:
      - Siklus berulang cepat: **Langkah 1 (Baca 1 Konteks visual + rumus eksak)** → **Langkah 2 (Tes Soal Baru + rincian alasan Benar/Kurang Benar/Salah seluruh 4 opsi)** → **Langkah 3 (Ulas Soal Terdahulu dari bank soal, memprioritaskan soal remedial/salah)** → lanjut konteks berikutnya.
      - **Mode Rollover Cepat (Isi Istirahat 15 Menit)**: Timer sesi `15:00` yang otomatis beralih ke **Rollover Cepat** saat sisa waktu `≤ 4:00` (atau dapat langsung dipilih kapan saja), dengan bilah hitung mundur per soal (`15`/`20`/`30` dtk), *auto-rollover* saat waktu soal habis (soal dilewati otomatis disisipkan ulang), jeda baca 3 detik setelah menjawab (`⏸ Tahan Baca` / `⏭ Soal Berikutnya`), serta **Ringkasan Sprint 15 Menit** yang tercatat ke Riwayat Sesi & Target Harian `localStorage`.
    - **Service Worker `portal-v12` & Mobile Polish**: Versi cache [sw.js](sw.js) dinaikkan ke `portal-v12` / `portal-runtime-v12` (`v2.5.0`), pembungkus `.table-scroll` di `renderMd()`, `contain: layout inline-size` pada `.chapter-content-card`, serta `max-width: 100vw` pada `.bottom-nav`.
    - **Hasil Uji (`http://localhost:8000` Desktop `1280x800` & Mobile `390x844`)**:
      - `merge_micro_drills.py` memverifikasi 13 matkul (`130` soal baru, `71` sudut belum terulas, `0` duplikat); `node --check app.js`, `node --check sw.js`, dan `verify_pwa.py` (21 target precache) lulus.
      - Chrome QA mengonfirmasi `Aktif (portal-v12 siap offline)`, `0` error konsol & `0` issue Chromium, Beranda menampilkan `2080` Bank Soal + `Database Visual` (`13 Matkul`, `118 Bab`, `2080 Total Soal`, `71 Sudut UAS Belum Terulas`, `650 Lab`), diagram `FLOW`/`HIERARCHY`/`CURVE`/`MATRIX`/`SCALE` bebas potong & bebas tumpang tindih, siklus **Baca 1 Konteks → Tes Baru (alasan Benar/Kurang Benar/Salah) → Soal Terdahulu** dan **Rollover Cepat** berjalan mulus + tercatat di `Riwayat Sesi`, serta Mobile `390x844` di `Belajar` (`Statistika Sesi 1`) memiliki `nav.bottom-nav` tepat `390px` (ke-5 tab tampil utuh tanpa overflow).

13. **Fitur Laporan Aktivitas Otomatis & Rentang Bebas (`portal-v13`)**:
    - **Pencatatan Log Aktivitas Lokal (`__activityLog` di `localStorage`)**: Mencatat cap waktu lokal (`ts`, `dateKey`, `timeStr`, `minuteOfDay`) untuk setiap soal yang dikerjakan (matkul, bab, benar/salah, durasi detik), bab yang dibaca & ditandai paham, langkah/sesi Baca–Tes 15 menit, flashcard & micro-drill, serta pelacak menit belajar aktif otomatis (per 15 detik aktif saat tab terlihat).
    - **Laporan Terjadwal Tanpa Server (`__activityReports` & `#report-ready-banner`)**:
      - **Laporan Siang** (default pukul `12:00`, rentang aktivitas `09:00–12:00`) dan **Laporan Harian** (default pukul `21:00`, rentang `00:00` sampai saat laporan).
      - Jam jadwal laporan dan rentang siang dapat diubah dan disimpan di **Pengaturan** (`⏰ Jadwal Laporan Aktivitas Otomatis`), termasuk tombol kembalikan ke default.
      - Pemicu otomatis tanpa server: berjalan saat aplikasi dibuka (`init`), kembali aktif (`visibilitychange` / `focus`), dan pengecekan ringan `setInterval` 30 detik saat aplikasi terbuka — menampilkan banner **"Laporan siap!"** sekaligus menyimpan laporan ke riwayat.
    - **Halaman Laporan (`#sec-laporan`, akses via sidebar `Laporan`, topbar `📋 Laporan`, banner, dan Statistik)**:
      - Ringkasan KPI hari ini, pembuat **Laporan Rentang Bebas** (tanggal + jam mulai & selesai + preset Siang/Seharian), kartu detail laporan dengan **grafik akurasi SVG inline** per matkul dan per bab, daftar bab terkuat, bab dibaca, topik terlemah, daftar soal salah untuk diulang (dengan pratinjau teks bersih), serta target besok.
      - Tombol **📋 Salin Teks (WhatsApp)** (format ringkas siap tempel tanpa data pribadi), **⬇ Unduh MD** (`laporan_aktivitas_<jenis>_<tanggal>.md` tanpa data pribadi), dan daftar **Riwayat Laporan Per Tanggal**.
    - **Cadangan JSON (`schema_version: 3`)**: Ekspor & impor cadangan JSON menyertakan penuh `__activityLog`, `__activityReports`, `__reportSettings`, tema, dan ukuran font tanpa data pribadi.
    - **Service Worker `portal-v13` & Integritas Data**: Cache [sw.js](sw.js) dinaikkan ke `portal-v13` / `portal-runtime-v13` (`v2.6.0`); seluruh isi `data/` tetap tidak diubah (`git status -s -- data/` bersih) dan seluruh path tetap relatif.
    - **Hasil Uji (`http://localhost:8000` Desktop `1280x800` & Mobile `390x844` + Simulasi Jam `?simTime=`)**:
      - `node --check app.js`, `node --check sw.js`, `verify_pwa.py` (21 target precache), dan pemeriksaan path relatif lulus 100%.
      - Simulasi jam di Chrome mengonfirmasi: pukul `10:30` banner belum muncul; aktivitas belajar (2 bab dibaca, 1 flashcard, 3 soal latihan, 1 micro-drill Baca–Tes) tercatat; pukul `12:05` banner **"Laporan Siang siap!"** (`09:00–12:00`) muncul otomatis dan tersimpan; pukul `21:05` banner **"Laporan Harian siap!"** (`00:00–21:05`) muncul otomatis dan tersimpan bersama Laporan Siang di riwayat tanggal yang sama.
      - Pembuatan laporan rentang bebas (`09:00–11:30`), salin teks WhatsApp, unduh `.md`, simpan & persistensi jadwal baru (`12:30` / `21:30`) lalu reset ke default, serta ekspor cadangan JSON (`9 log aktivitas & 3 riwayat laporan`) lulus tanpa data pribadi.
      - Tampilan Mobile `390x844` pada Halaman Laporan dan Pengaturan lulus tanpa *horizontal overflow*, label grafik SVG (`50% (2/4)`) tampil penuh tanpa terpotong, pratinjau soal salah bersih dari token `**`/`$`, dan `0` error konsol.

---

### Hal yang Tidak Dapat Berjalan Tanpa Server / Keterbatasan Mode Statis
- **Pustaka Python di luar `stdlib + numpy + pandas`**: Sebanyak 96 lab yang mengimpor `scipy`, `scikit-learn`, atau `matplotlib` tidak dieksekusi di browser dan disajikan sebagai contoh baca-saja beserta output yang diharapkan.
- **Penyimpanan ke folder disk server secara langsung**: Digantikan oleh unduhan browser (`Blob` + `<a download>`) dan riwayat `localStorage`.
- **Sinkronisasi lintas perangkat**: Karena tanpa database/server, data `localStorage` hanya tersimpan di browser dan perangkat yang digunakan saat itu; namun pengguna dapat **mengekspor & mengimpor cadangan `.json`** dari menu **Pengaturan** untuk memindahkan progres antar perangkat.
- **Akses Offline Penuh Sebelum Kunjungan Pertama**: Aset lokal (`index.html`, `styles.css`, `app.js`, `manifest.json`, ikon, dan seluruh `data/`) di-*precache* oleh `sw.js`, sedangkan CDN (KaTeX, Marked.js, Pyodide, Google Fonts) di-*cache* ke `portal-runtime-v13` setelah pertama kali dimuat.

---

### Langkah Berikutnya
1. *(Opsional)* Perbarui pula arsip [paket-semester3](../paket-semester3/) & `portal-belajar-semester3.zip` apabila ingin menyertakan fitur Visualisasi Eksak & Sprint Rollover 15 Menit pada paket offline `file://` Semester 3.
2. *(Opsional)* Tambahkan filter khusus `"Hanya Sudut UAS Belum Terulas"` pada mode Rollover Cepat jika dibutuhkan latihan ekspres 5 menit khusus materi baru.
