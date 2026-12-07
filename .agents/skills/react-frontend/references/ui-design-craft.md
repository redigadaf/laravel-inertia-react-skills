# UI Design Craft & UX Standards

Panduan pendalaman desain dari *frontend-design* dan *ui-ux-pro-max* agar tampilan **Laravel + Inertia + React JS + shadcn/ui** terlihat rapi, modern, berkarakter, dan terasa seperti produk produksi kelas atas.

---

## 1. Tentukan Arah Visual Sebelum Coding (2-Minute Design Plan)

Jangan langsung menulis JSX tanpa arah. Untuk setiap halaman atau fitur baru, tentukan 4 hal ini terlebih dahulu:

1. **Mode Halaman**:
   - **Operate** *(Dashboard, Admin, CRUD, Settings)*: Utamakan keterbacaan cepat, hierarki aksi, dan efisiensi kerja.
   - **Persuade** *(Landing Page, Pricing, Auth)*: Utamakan daya tarik visual, ritme ruang lega, dan kejelasan CTA.
   - **Read** *(Dokumentasi, Detail Laporan, Artikel)*: Utamakan lebar baca nyaman (`max-w-3xl`), kontras teks, dan struktur heading.
2. **Identitas Warna & Atmosfer (Sesuai Domain)**:
   - Jangan biarkan proyek memakai tema hitam-putih polos tanpa karakter. Tetapkan karakter netral (`slate`, `stone`, atau `zinc`) dan **1 warna aksen brand** (`--primary`, `--ring`) di `app.css` sesuai domain aplikasi (misal *emerald/teal* untuk klinik/kesehatan, *indigo/blue* untuk SaaS, *amber/stone* untuk retail/F&B).
   - Gunakan warna semantik untuk status dengan gaya *subtle tint* (misal `bg-emerald-500/10 text-emerald-600 border-emerald-500/20`) agar terlihat modern dan tidak menyilaukan.
3. **Tipografi yang Punya Karakter**:
   - Gunakan font UI modern yang bersih (**Plus Jakarta Sans**, **Geist**, **DM Sans**, atau **Instrument Sans**) dan font monospace (**Geist Mono** / **JetBrains Mono**) untuk ID, kode, atau angka teknis.
   - Terapkan skala yang tegas: `text-2xl font-semibold tracking-tight` untuk judul halaman, `text-sm text-muted-foreground` untuk subjudul, dan `tabular-nums` pada semua angka/harga/metrik di tabel atau kartu statistik.
4. **Satu *Signature Element***:
   - Pilih **1 titik fokus yang berkarakter** pada halaman (misal *quick-view Sheet* untuk detail data, *command palette* `Cmd+K`, *status timeline* vertikal, atau ringkasan metrik asimetris), dan jaga area lainnya tetap tenang serta disiplin.

---

## 2. Tata Letak, Kedalaman & Ritme Ruang (*Spatial Craft*)

- **3 Lapisan Permukaan (*Surface Layering*)**:
  - Bedakan latar shell (`bg-muted/30`), area kerja/kartu (`bg-card` + `border` halus `border-border/60`), dan elemen melayang (`Popover`/`Dialog`/`Sheet`) tanpa mengandalkan *drop-shadow* tebal.
- **Proporsi & Variasi Layout (Anti-Monoton)**:
  - **Halaman Dashboard / List (Mode *Operate*)**: Pakai shell `Sidebar` + topbar *breadcrumb* yang ringkas, kepadatan lebih rapat (`space-y-6`, `gap-4`). Susun: *Page Header* (judul + deskripsi 1 baris + CTA utama di kanan) → *KPI/Summary Cards* (bila relevan) → *Filter Toolbar* → *Table / List* dengan aksi ringkas (`DropdownMenu` titik tiga) → *Pagination*.
  - **Halaman Landing / Marketing (Mode *Persuade*)**: Pakai *Top Navbar* minimalis (tanpa sidebar), kontainer `max-w-6xl`/`max-w-7xl`, dan ritme ruang jauh lebih lega (`py-16`–`py-24` antar seksi). Buka dengan *Hero* yang kuat (headline tegas + subjudul ringkas + CTA utama + *visual/live preview* produk), diikuti seksi *Feature Showcase* / *Social Proof* / *Pricing* yang tidak terlihat seperti kartu dashboard admin.
  - **Halaman Form / Settings**: Batasi lebar (`max-w-2xl`) atau gunakan *2-column split* (judul & deskripsi seksi di kiri, `Card` input di kanan) agar tidak melar memenuhi layar lebar.
  - **Detail Cepat**: Gunakan `Sheet` (*slide-over drawer*) untuk pratinjau/edit cepat tanpa memaksa user berpindah halaman terus-menerus.
- **Konsistensi Padding & Gap**:
  - Jaga ritme jarak yang konsisten dalam satu halaman (misal `space-y-6` antar seksi, `gap-4` antar kartu, `p-5` atau `p-6` di dalam `Card`).

---

## 3. Micro-Craft, Interaksi & Copywriting

- **Header & Tombol yang Tegas**:
  - Gunakan kata kerja aktif dan spesifik pada tombol (*"Simpan perubahan"*, *"Tambah pasien"*, *"Terbitkan"*, bukan *"Submit"* atau *"OK"*).
  - Ikon `lucide-react` di dalam tombol cukup berukuran `size-4` dengan jarak `gap-2`.
- **Loading & Empty State yang Hidup**:
  - Untuk *loading state* (`<Deferred>` atau transisi data), gunakan `Skeleton` yang meniru bentuk konten aslinya—jangan hanya spinner di tengah layar kosong.
  - Untuk *empty state*, tampilkan ikon di dalam wadah lembut (`rounded-full bg-muted p-3`), judul singkat, 1 kalimat penjelasan yang solutif, dan tombol CTA langsung.
- **Motion Terukur**:
  - Gunakan transisi halus `transition-colors duration-150` pada hover baris tabel, tombol, dan navigasi. Hindari animasi memantul (*bounce*) atau efek dekoratif yang memperlambat kerja user, dan hormati `prefers-reduced-motion`.

---

## 4. Standar Kualitas UX (Wajib Dipenuhi)

1. **Aksesibilitas**: Kontras teks minimal 4.5:1 di light & dark mode; jangan hapus *focus ring*; tombol ikon saja wajib punya `aria-label` atau `sr-only`.
2. **Responsif di Semua Ukuran Layar (Mobile → Tablet → Desktop)**:
   - Gunakan pendekatan **mobile-first** (`sm:`, `md:`, `lg:`, `xl:`); hindari lebar piksel tetap yang kaku (misal `w-[500px]`)—selalu gunakan `w-full max-w-...`.
   - **Shell & Navigasi:** Di mobile, `Sidebar` / menu topbar harus berubah menjadi `Sheet` / drawer yang nyaman; di layar sangat lebar (`xl`/`2xl`), jaga keterbacaan dengan kontainer terukur (`max-w-7xl mx-auto`).
   - **Tabel, Dialog & Teks Panjang:** Bungkus tabel dengan `overflow-x-auto`, batasi tinggi `Dialog`/`Sheet` (`max-h-[90vh] overflow-y-auto`), gunakan `flex-wrap` pada toolbar/tombol aksi, serta `truncate`/`break-words` untuk teks panjang agar tidak memicu *horizontal scroll* pada halaman.
   - **Touch & Mobile:** Area klik/sentuh nyaman (target ≥ 44×44px di mobile, jarak antar tombol ≥ 8px); jangan sembunyikan aksi penting hanya di balik `hover`.
3. **Stabilitas Layout**: Sisakan ruang (*reserve space*) pada gambar/konten dinamis untuk mencegah *layout shift* (CLS).
4. **Form & Error**: `Label` harus selalu terlihat (jangan pakai `placeholder` sebagai pengganti label); tampilkan pesan error tepat di bawah field terkait.
5. **Visualisasi Data / Chart**: Jika menampilkan grafik, wajib sertakan tooltip, legenda, dan label teks/ikon agar makna tidak bergantung pada warna saja.
