# Konvensi shadcn/ui & Tailwind CSS

Panduan penggunaan komponen `shadcn/ui` dan styling Tailwind agar konsisten, aksesibel, dan mudah dirawat.

## Aturan Wajib Full `shadcn/ui`

1. **Tanpa Elemen UI HTML Native**:
   - **Dilarang** menggunakan `<button>`, `<input>`, `<select>`, `<textarea>`, `<label>`, `<table>`, atau membuat modal/dropdown/tabs/tooltip manual.
   - Selalu gunakan padanan `shadcn/ui`: `Button`, `Input`, `Select`, `Textarea`, `Checkbox`, `Switch`, `Label`, `Table`, `Card`, `Dialog`, `AlertDialog`, `DropdownMenu`, `Tabs`, `Badge`, `Pagination`, `Separator`, dll.
   - Elemen HTML (`div`, `section`, `main`, `header`, `form`) hanya dipakai sebagai wrapper struktur layout semantik.
2. **Jangan modifikasi komponen dasar `@/components/ui/*` untuk kebutuhan satu fitur saja**:
   - Jika butuh variasi khusus fitur (misalnya tombol aksi tabel atau modal konfirmasi hapus), buat wrapper component di `components/shared/` atau folder fitur terkait (`pages/<Fitur>/components/`).
3. **Wajib Install via CLI Jika Komponen Belum Ada**:
   - Jangan pernah *fallback* ke HTML native jika komponen belum tersedia. Jalankan `npx shadcn@latest add <component>` agar dependensi Radix/Lucide dan path alias tetap sinkron.
4. **Gunakan `cn()` untuk class dinamis**:
   - Selalu gabungkan class kondisional menggunakan `cn` dari `@/lib/utils`, bukan string concatenation manual.
5. **Konsistensi Ikon (`lucide-react`)**:
   - Gunakan ikon dari `lucide-react` (bawaan `shadcn/ui`); jangan mencampur dengan library ikon lain atau SVG manual.

## Pola Form & Aksesibilitas

- Gunakan pasangan `Label` + `Input` / `Select` / `Textarea` dengan `htmlFor` dan `id` yang cocok.
- Untuk `Select` / `RadioGroup`, hubungkan dengan `onValueChange={(val) => setData('field', val)}`; untuk `Checkbox` / `Switch`, gunakan `onCheckedChange={(checked) => setData('field', checked)}`. Jangan gunakan `<SelectItem value="">` (string kosong memicu error Radix UI—pakai nilai sentinel seperti `"all"`).
- Tampilkan pesan error validasi di bawah field terkait dengan atribut aksesibel (`aria-invalid={Boolean(errors.field)}`).
- Nonaktifkan tombol submit saat `processing` bernilai `true` dan tampilkan indikator loading yang jelas (misal spinner + teks).
- Untuk aksi destruktif (hapus data), selalu gunakan `AlertDialog` atau `Dialog` konfirmasi—jangan gunakan `window.confirm()`.

## Pola Tabel & Data Display

- Pisahkan kolom/baris tabel atau aksi per baris ke sub-komponen jika halaman `Index.jsx` mulai panjang.
- Selalu sediakan **Empty State** yang informatif saat data kosong (terutama saat hasil pencarian/filter tidak ditemukan).
- Pastikan tampilan **responsif di mobile**: bungkus tabel lebar dengan `overflow-x-auto`, gunakan grid adaptif (`grid-cols-1 md:grid-cols-...`), dan susun toolbar/filter dengan `flex-wrap` agar tidak meluber di layar kecil.
- Gunakan token warna semantik Tailwind/shadcn (`bg-background`, `text-foreground`, `text-muted-foreground`, `text-destructive`, `border`) agar mendukung light/dark mode secara otomatis.

## Anti-AI-Slop & UI Craft

Terapkan prinsip berikut agar tampilan terasa seperti aplikasi produksi yang matang, bukan template generik AI:

1. **Ikuti Desain Proyek yang Ada**:
   - Selalu cek halaman/komponen yang sudah ada (spacing, radius, ukuran font, pola header) sebelum mendesain halaman baru agar konsisten.
2. **Hindari Dekorasi Klise**:
   - Jangan gunakan gradien mencolok (seperti ungu/biru neon), *glassmorphism* berlebihan, *drop-shadow* tebal, atau *hover bounce* yang mengganggu.
   - Jangan bungkus semua elemen ke dalam *card-in-card* jika cukup dipisahkan dengan spacing, heading, atau `Separator`.
3. **Disiplin Warna & Tipografi**:
   - Gunakan palet netral (`background`, `muted`, `border`) sebagai mayoritas tampilan, plus maksimal 1 warna aksen (`primary`) untuk aksi utama.
   - Gunakan warna semantik (`destructive`, badge status) hanya untuk makna nyata, bukan hiasan warna-warni.
   - Jaga hierarki ukuran teks dan berat font (`text-2xl font-semibold` untuk judul halaman, `text-sm text-muted-foreground` untuk deskripsi).
4. **Tanpa Konten & Ikon Berlebihan**:
   - Jangan menempelkan ikon/emoji di setiap judul, label, atau tombol jika teksnya sudah cukup jelas.
   - Jangan membuat statistik, metrik, atau teks marketing palsu (*placeholder fluff*) yang tidak berasal dari data nyata atau kebutuhan fitur.
5. **Modern UI Polish**:
   - Gunakan `border` tipis dan kontras latar lembut (`bg-muted/40`) untuk membedakan area navigasi/header, alih-alih shadow tebal.
   - Tambahkan `tracking-tight` pada heading utama dan `tabular-nums` pada angka di tabel/harga/metrik agar sejajar rapi.
   - Gunakan `Sheet` / `Dialog` untuk detail atau form ringan, `DropdownMenu` (titik tiga) untuk aksi baris tabel yang banyak, `Skeleton` untuk *loading state*, serta *empty state* yang memberi arah tindakan jelas (tombol CTA).


