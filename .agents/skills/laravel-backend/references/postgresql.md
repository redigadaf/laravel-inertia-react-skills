# Konvensi PostgreSQL di Laravel

Panduan praktis query, migration, dan transaksi khusus PostgreSQL.

## Pencarian & Query

- **Case-insensitive search**: Di PostgreSQL, operator `LIKE` bersifat *case-sensitive*. Selalu gunakan **`ILIKE`** untuk fitur pencarian teks:
  ```php
  $query->where('name', 'ilike', "%{$search}%");
  ```
- **Parameter binding**: Jangan pernah menyisipkan variabel langsung ke `DB::raw()` / `whereRaw()`. Selalu gunakan binding array (`whereRaw('...', [$val])`) atau Query Builder standar.
- **Cegah N+1**: Selalu gunakan `with([...])` atau `loadMissing([...])` sebelum memetakan data ke Resource/Inertia props.

## Migration & Indexing

- Tambahkan `->index()` pada kolom yang sering dipakai untuk `WHERE`, `ORDER BY`, atau filter (seperti `status`, `created_at`, `foreignId()->constrained()`).
- Untuk kolom `jsonb`, gunakan `jsonb` (bukan `json`) jika perlu indexing atau query path JSON.
- Untuk constraint unik pada model dengan `SoftDeletes`, pertimbangkan partial unique index (`WHERE deleted_at IS NULL`) via migration jika data yang sudah dihapus boleh dibuat ulang dengan nilai sama.

## Transaksi & Concurrency

- Bungkus operasi tulis yang menyentuh lebih dari satu tabel atau membutuhkan konsistensi data dengan `DB::transaction(function () { ... })`.
- Untuk pengurangan saldo, kuota, atau stok yang rawan *race condition*, gunakan `lockForUpdate()` di dalam `DB::transaction(...)`.
