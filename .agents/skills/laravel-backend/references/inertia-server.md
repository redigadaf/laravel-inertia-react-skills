# Pola Server-Side Inertia.js (Laravel)

Referensi penulisan respons Inertia di sisi Laravel (mendukung Inertia v2 dan v3).

## Kontrak Halaman & Route

- Nama komponen pada `Inertia::render('Users/Index', [...])` harus cocok persis (termasuk huruf besar/kecil) dengan struktur file di frontend (`resources/js/pages/` atau `Pages/`).
- Selalu beri nama route (`->name('...')`) pada `routes/web.php` agar kompatibel dengan Ziggy maupun Wayfinder.

## Shared Props (`HandleInertiaRequests`)

- Batasi `auth.user` hanya pada kolom yang dibutuhkan UI (misalnya `id`, `name`, `email`, `role`)—jangan kirim seluruh object `$request->user()`.
- Sediakan `flash` secara konsisten:
  ```php
  'flash' => [
      'success' => fn () => $request->session()->get('success'),
      'error' => fn () => $request->session()->get('error'),
  ],
  ```

## Pagination & Filtering Aman

- Selalu gunakan `paginate()` (bukan `get()`) untuk halaman daftar, disertai `withQueryString()` agar filter/search tidak hilang saat pindah halaman:
  ```php
  $users = User::query()
      ->when($request->string('search')->toString(), fn ($q, $search) =>
          $q->where('name', 'ilike', "%{$search}%")
      )
      ->latest()
      ->paginate(15)
      ->withQueryString()
      ->through(fn ($user) => UserResource::make($user)->resolve());
  ```
- Kirim kembali nilai filter aktif (`'filters' => $request->only(['search'])`) agar state input di frontend tetap sinkron.

## Optional & Deferred Props (v2 / v3)

- Gunakan `Inertia::optional(fn () => ...)` untuk data yang hanya dimuat saat *partial reload* (`only: [...]`). Hindari `Inertia::lazy()` karena sudah dihapus di Inertia v3.
- Gunakan `Inertia::defer(fn () => ...)` untuk data berat (misalnya statistik dashboard) agar halaman awal langsung terbuka cepat.

## Mutasi & Redirect

- Setelah `POST`, `PUT`, `PATCH`, atau `DELETE`, selalu kembalikan redirect standar Laravel dengan flash message (`to_route('users.index')->with('success', 'Data berhasil disimpan.')` atau `back()->with('success', ...)`).
- Jangan kembalikan `Inertia::render()` langsung dari endpoint mutasi (agar tidak memicu *double-submit* saat user me-refresh browser).

## Autentikasi & Otorisasi

- **Gunakan Session-Based Auth (`web` guard):** Untuk halaman Inertia (termasuk login standar, Breeze/Fortify, atau Socialite), gunakan cookie session + CSRF—**jangan** pakai JWT atau token `localStorage`.
- Saat login manual, wajib panggil `$request->session()->regenerate()`; saat logout, panggil `Auth::logout()`, `$request->session()->invalidate()`, dan `$request->session()->regenerateToken()`.
- **API terpisah (`routes/api.php`):** Jika aplikasi juga melayani mobile/third-party API, baru gunakan **Laravel Sanctum**.
- Cek konvensi proyek untuk role/permission (`Policy`/`Gate` bawaan vs `spatie/laravel-permission`) sebelum menambah aturan otorisasi baru.

## Optimasi Kecepatan Server

- **Select Kolom Seperlunya:** Pada halaman daftar (`Index`), gunakan `->select([...])` agar kolom `text`/`jsonb` yang besar tidak ikut ditarik jika tidak ditampilkan.
- **Cache Data Referensi:** Gunakan `Cache::remember()` untuk data master atau statistik berat yang jarang berubah (jangan lupa *invalidate cache* saat data diubah).
- **Queue Proses Lambat:** Pindahkan pengiriman email, generate PDF/Excel besar, atau webhook eksternal ke **Queue** (`ShouldQueue`) agar respons HTTP ke user tetap instan.


