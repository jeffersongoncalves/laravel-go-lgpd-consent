![Laravel Go LGPD Consent](banners/laravel-go-lgpd-consent.png)

# Laravel Go LGPD Consent

[![Release](https://img.shields.io/github/v/release/jeffersongoncalves/laravel-go-lgpd-consent?style=flat-square)](https://github.com/jeffersongoncalves/laravel-go-lgpd-consent/releases)
[![Tests](https://img.shields.io/github/actions/workflow/status/jeffersongoncalves/laravel-go-lgpd-consent/tests.yml?branch=main&label=tests&style=flat-square)](https://github.com/jeffersongoncalves/laravel-go-lgpd-consent/actions/workflows/tests.yml)
[![License](https://img.shields.io/github/license/jeffersongoncalves/laravel-go-lgpd-consent?style=flat-square)](LICENSE.md)

LGPD consent (art. 7, I and art. 8) for [Laravel for Go](https://go.laravel.com): a `POST lgpd/consent` endpoint for cookie banners that records a user's or a visitor's choice in the append-only ledger of [laravel-go-privacy](https://github.com/jeffersongoncalves/laravel-go-privacy), the LGPD `marketing` purpose, and claiming a visitor's choices when they log in.

Go port of [jeffersongoncalves/laravel-lgpd-consent](https://github.com/jeffersongoncalves/laravel-lgpd-consent).

> Laravel for Go is in beta (0.x). This module follows it and may break with it until 1.0.

## Installation

```bash
go get github.com/jeffersongoncalves/laravel-go-lgpd-consent
```

```go
import (
	"github.com/jeffersongoncalves/laravel-go-lgpd"
	"github.com/jeffersongoncalves/laravel-go-lgpd-consent"
	"github.com/jeffersongoncalves/laravel-go-privacy"
)

laravel.Options{
	Packages: []laravel.Package{
		lgpd.New(func(cfg *privacy.Config) {
			cfg.Purposes = map[string]privacy.Purpose{"marketing": lgpdconsent.Marketing()} // 2026-11, 1 year
		}),
		lgpdconsent.New(),
	},
}
```

| Env | Default | |
|---|---|---|
| `LGPD_CONSENT_ROUTE` | `lgpd/consent` | Path of the endpoint (web group, named `lgpd.consent`) |

`lgpdconsent.New(func(cfg *lgpdconsent.Config){ cfg.UserKind = "Customer" })` sets the subject kind recorded for logged-in users (default `User`; the id is `auth.ID`).

## Usage

The banner posts JSON:

```js
fetch('/lgpd/consent', {method: 'POST', headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({purpose: 'marketing', granted: true})})
// {"purpose": "marketing", "action": "granted", "version": "2026-11", "expires_at": "..."}
```

A visitor gets an anonymous id in the `lgpd_consent_id` cookie. After a login, carry their choices over:

```go
lgpdconsent.ClaimVisitor(r, privacy.NewSubject("User", user.ID))

privacy.From(r).Has(r, privacy.ForUser(subject), "marketing", "") // current terms, unexpired
```

A bad body or an undeclared purpose answers `422`; other errors come back as `error`. Differences from the PHP package: no middleware or Blade banner (bring your own markup), and the ledger is the engine's.

## Testing

```bash
go test ./...
```

## License

The MIT License (MIT). See [LICENSE](LICENSE.md).
