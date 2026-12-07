# Pest + Inertia Examples & `.docs/testing/` Report Template

## 1. Inertia Test Patterns (Pest)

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

## 2. `.docs/testing/<feature-name>.md` Report Template

Use this concise format when writing QA reports to `.docs/testing/`:

```markdown
# Testing Report: <Feature Name>

- **Date:** YYYY-MM-DD
- **Scope:** <Endpoints / Pages tested>

## Summary
- Backend (`php artisan test`): <Pass/Fail — actual test & assertion counts>
- Frontend (`npm run build`): <Pass/Fail>

## Scenarios Tested
- [x] Authentication & Authorization (`Policy` / `403` / guest redirect)
- [x] Happy path CRUD & `assertInertia` props/component
- [x] Input validation (`FormRequest` errors) & Security (IDOR / Mass Assignment / Prop Leak)
- [ ] Visual browser check *(check only if actually executed)*

## Findings / Notes
- <Record any failures/issues found, or "No issues found" if all passed>
```
