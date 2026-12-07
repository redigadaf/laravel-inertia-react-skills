# Pola Client-Side Inertia.js + React

Referensi penggunaan Inertia.js di sisi React (kompatibel dengan Inertia v2 dan v3).

## Navigasi & Head

- **Navigasi internal**: Selalu gunakan `<Link href={...}>` dari `@inertiajs/react` (bukan `<a>` biasa agar tidak full-page reload).
- **Navigasi programatik**: Gunakan `router.visit()`, `router.get()`, `router.post()`, dll. bersama route helper proyek (Ziggy `route()` atau Wayfinder).
- **Title & Meta**: Gunakan `<Head title="Judul Halaman" />` di setiap Page component.
- **Persistent Layout**:
  ```jsx
  Index.layout = (page) => <AppLayout title="Users">{page}</AppLayout>;
  ```

## Form Handling (`useForm`)

- Gunakan `useForm` untuk semua form yang berinteraksi dengan backend:
  ```jsx
  const { data, setData, post, put, processing, errors, reset } = useForm({
      name: user?.name ?? '',
      email: user?.email ?? '',
  });
  ```
- Saat `e.preventDefault()`, kirim form menggunakan route helper proyek:
  - **Ziggy**: `post(route('users.store'))` atau `put(route('users.update', user.id))`
  - **Wayfinder**: `submit(UserController.store())` atau `post(store.url())`
- Gunakan callback `onSuccess` untuk menutup modal, reset form, atau memicu toast jika diperlukan.
- Untuk upload file bersama `PUT`/`PATCH`, kirim sebagai `POST` dengan `_method: 'put'` (keterbatasan multipart form PHP) atau gunakan `router.post(url, { _method: 'put', ... })`.

## Shared Props & Flash Message

- Ambil `auth`, `flash`, atau shared props lain melalui `usePage().props`:
  ```jsx
  const { auth, flash } = usePage().props;
  ```
- Selalu gunakan optional chaining (`auth?.user`, `flash?.success`) agar aman saat prop belum dikirim.
- Untuk notifikasi *flash message* (misal di `AppLayout`), pantau `flash` dengan `useEffect` agar toast/alert muncul sekali per perubahan:
  ```jsx
  useEffect(() => {
      if (flash?.success) toast.success(flash.success);
      if (flash?.error) toast.error(flash.error);
  }, [flash]);
  ```

## Pagination & Reload Parsial

- Untuk halaman daftar (*list/table*), selalu render navigasi **pagination** saat backend mengirim objek paginator Laravel (`links`, `meta`, atau `prev_page_url`/`next_page_url`).
- Gunakan `<Link href={link.url} preserveScroll preserveState>` untuk tombol halaman agar posisi scroll dan state filter tetap terjaga, serta nonaktifkan tombol jika `link.url` bernilai `null`.
- Buat komponen pagination yang reusable di `components/shared/Pagination.jsx` agar tidak ditulis ulang di setiap halaman.
- Untuk filter/pencarian di tabel:
  ```jsx
  // Contoh dengan Ziggy (sesuaikan jika proyek memakai Wayfinder)
  router.get(route('users.index'), { search }, {
      preserveState: true,
      preserveScroll: true,
      replace: true,
      only: ['users', 'filters'],
  });
  ```
- Selalu debounce input pencarian (misal 300ms) sebelum memanggil `router.get` agar tidak membanjiri server.
- Manfaatkan fitur Inertia modern (`<Deferred>`, `<WhenVisible>`, `prefetch`, `usePoll`, serta `useHttp` dan *optimistic updates* jika memakai Inertia v3) alih-alih membuat fetch manual tanpa alasan jelas.

## Optimasi Kecepatan Frontend

- **Prefetching Navigasi:** Gunakan `<Link prefetch>` (Inertia v2/v3) pada menu utama/sidebar agar halaman terasa instan saat diklik.
- **Code Splitting Komponen Berat:** Gunakan `React.lazy()` + `Suspense` untuk library berat yang tidak langsung tampil di awal (misal *chart*, *rich-text editor*, atau *PDF viewer*).
- **Optimasi Media:** Gunakan format gambar ringan (`WebP`/`AVIF`), `loading="lazy"`, serta dimensi `width`/`height` yang jelas.

