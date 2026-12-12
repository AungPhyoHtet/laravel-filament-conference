## Eloquent

- Never use `$fillable` or `$guarded` fields. We run `Model::unguard()` application-wide.

## Facades

- Always favor Laravel facades over their helper function equivalents: `Auth::user()` over `auth()->user()`, `Request::ip()` over `request()->ip()`, `App::isLocal()` over `app()->isLocal()`, `Date::now()` over `now()`. The same applies to `config()`, `cache()`, `session()` and similar helpers.
- Inside Filament panels, use `Filament::auth()` instead of `Auth` so the panel's guard is respected.
- Blade views may keep using helpers.
