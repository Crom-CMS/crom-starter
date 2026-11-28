# Crom starter

Laravel + [Crom](https://github.com/Crom-CMS/Crom) starter project. Create a new site in one command:

```bash
composer global require crom/cli
crom new my-site
```

Or:

```bash
composer create-project crom/starter my-site
cd my-site
php artisan crom:make-user
php artisan serve
```

Then open **http://127.0.0.1:8000/crom** and log in.

`create-project` will:

1. Install Laravel 12 and `crom/crom`
2. Copy `.env`, generate `APP_KEY`, create SQLite
3. Run migrations
4. Run `php artisan crom:install` (config, CP assets, starter content & theme)

The first super admin is **not** created automatically (so installs stay non-interactive). Run `crom:make-user` once.

## Requirements

- PHP **8.2+** (`fileinfo`; `mbstring`, `gd`, `intl`, `zip` recommended)
- Composer 2
- No Node.js required on the server (Crom CP assets ship prebuilt)

## Local development (before Packagist)

Path packages are `dev` stability, so pass `--stability=dev`:

```bash
composer create-project crom/starter my-site \
  --repository='{"type":"path","url":"/absolute/path/to/crom-starter"}' \
  --repository='{"type":"path","url":"/absolute/path/to/Crom"}' \
  --stability=dev \
  --no-interaction
```

Or clone this repo next to `Crom`, then:

```bash
composer config repositories.crom path ../Crom
composer require crom/crom:@dev
php artisan crom:install --no-interaction
php artisan crom:make-user
php artisan serve
```

## Useful commands

```bash
php artisan crom:doctor          # shared-hosting / install checks
php artisan crom:make-user       # another CP user
php artisan crom:index           # rebuild content index after hand-edits
```

## License

MIT. See [LICENSE](LICENSE). Crom itself is MIT — see the [Crom repository](https://github.com/Crom-CMS/Crom).
