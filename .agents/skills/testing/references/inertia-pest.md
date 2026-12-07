# Contoh Pest + Inertia & Template Laporan `.docs/testing/`

## 1. Pola Test Inertia (Pest)

```php
use App\Models\User;
use Inertia\Testing\AssertableInertia as Assert;

it('renders users index with pagination and search filter', function () {
    $admin = User::factory()->create(['role' => 'admin']);
    User::factory()->count(3)->create();

    $this->actingAs($admin)
        ->get(route('users.index', ['search' => $admin->name]))
        ->assertOk()
        ->assertInertia(fn (Assert $page) => $page
            ->component('Users/Index')
            ->has('users.data', 1)
            ->where('filters.search', $admin->name)
        );
});

it('forbids non-admin from deleting users', function () {
    $user = User::factory()->create(['role' => 'staff']);
    $target = User::factory()->create();

    $this->actingAs($user)
        ->delete(route('users.destroy', $target))
        ->assertForbidden();
});

it('prevents mass assignment and sensitive prop leaks', function () {
    $user = User::factory()->create(['role' => 'staff']);

    $this->actingAs($user)
        ->post(route('profile.update'), [
            'name' => 'Updated Name',
            'role' => 'admin',
        ])
        ->assertRedirect();

    expect($user->fresh()->role)->toBe('staff');

    $this->actingAs($user)
        ->get(route('dashboard'))
        ->assertInertia(fn (Assert $page) => $page
            ->missing('auth.user.password')
            ->missing('auth.user.remember_token')
        );
});
```

## 2. Template Laporan `.docs/testing/<nama-fitur>.md`

Gunakan format ringkas berikut saat menulis laporan ke `.docs/testing/`:

```markdown
# Testing Report: <Nama Fitur>

- **Tanggal:** YYYY-MM-DD
- **Scope:** <Endpoint / Halaman yang diuji>

## Ringkasan Hasil
- Backend (`php artisan test`): <Pass/Fail — jumlah test & assertions aktual>
- Frontend (`npm run build`): <Pass/Fail>

## Skenario yang Diuji
- [x] Autentikasi & Otorisasi (`Policy` / `403` / redirect guest)
- [x] Happy path CRUD & `assertInertia` props/component
- [x] Validasi input (`FormRequest` errors)
- [ ] Uji browser visual *(centang hanya jika benar-benar dijalankan)*

## Temuan / Catatan
- <Catat error yang ditemukan, atau tulis "Tidak ada temuan" jika semua lulus>
```
