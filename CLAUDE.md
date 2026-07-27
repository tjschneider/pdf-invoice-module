# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

An OXID eShop module that adds invoice and delivery-note PDF export to the admin order overview (Orders → Overview). Forked from `OXIDprojects/pdf-invoice-module`.

**The repository is mid-migration.** The code on `master` is v2.2.1, written for OXID eShop 6. A rewrite to run on OXID eShop 7 is planned and broken into issues #1–#17 under the `3.0.0` milestone. Nothing has been ported yet — assume any file you open is still OXID 6 code.

Read the issue you are working on first; each carries its own acceptance criteria and its blockers.

## Target platform

* OXID eShop 7.4 / 7.5 CE, PHP 8.3+
* Twig templates (admin theme id `admin_twig`)
* mPDF for PDF generation

## Decisions already taken — do not re-litigate

| | |
| --- | --- |
| Composer package | `y-square/ys_invoice_pdf` (was `oxid-projects/pdf-invoice-module`) |
| Module id | `ys_invoice_pdf` (was `invoicepdf`) |
| PHP namespace | `YSquare\InvoicePdf\` → `src/` |
| Metadata version | **2.0**, not 2.1 (2.1 only adds `smartyPluginDirectories`, which is Smarty-only) |
| PDF engine | `mpdf/mpdf` ^8.3, replacing the vendored TCPDF 4.8.007 |
| Templates | Twig only — `oxid-esales/smarty-component` has no 7.4/7.5 release |
| Layout | Clean redesign, gated on the mockup approved in #6 |
| ZUGFeRD / Factur-X | Deferred to 3.1 (#17). 3.0.0 only prepares the ground |

## OXID 7 API facts

Verified against CE 7.5 source. These are the traps in this particular codebase — the OXID 6 code uses every one of the removed APIs.

**Removed — do not use:**

| Removed | Use instead |
| --- | --- |
| `$this->getConfig()` on models/controllers | `Registry::getConfig()` |
| `Config::getRequestParameter()` | `Registry::getRequest()->getRequestEscapedParameter()` |
| `Config::isUtf()` | nothing — OXID 7 is UTF-8 only |
| `Config::getModulesDir()` | — |
| global `getStr()` | `\OxidEsales\Eshop\Core\Str::getStr()` |
| metadata `files` key | PSR-4 autoloading via composer |
| metadata `blocks` key | Twig template extension (Smarty-only in OXID 7) |
| `oe:module:install-configuration` | `oe:module:install` + `oe:module:activate` |
| `oxid-esales/testing-library` | PHPUnit 10 / Codeception 5 |
| composer `target-directory`, `source-directory`, `blacklist-filter` | — modules run from `vendor/`, not copied to `source/modules/` |

**Still present — safe to use:** `Config::getImagePath()` / `getImageDir()` / `getCurrencyObject()` / `getActShopCurrencyObject()` / `getConfigParam()`, `Registry::getUtilsDate()`, `Utils::setHeader()` / `showMessageAndExit()`, `ViewConfig::getHiddenSid()` / `getModuleUrl()`, `DatabaseProvider::getMaster()`, `TableViewNameGenerator`, `Core\Field::T_RAW`, and `Core\Base::getService(string $id): object` for DI.

**Template conventions:**

* Module templates go in `views/twig/` and are auto-registered as `@ys_invoice_pdf/…` — no metadata entry needed.
* Shop templates are extended from `views/twig/extensions/themes/<themeId>/<template>.html.twig` using `{% extends %}` + `{% block %}` + `{{ parent() }}`.
* Admin translations live in `views/admin_twig/<lang>/*_lang.php`; frontend ones in `translations/<lang>/`.
* `assets/` is symlinked to `source/out/modules/ys_invoice_pdf/`; reference via `oViewConf.getModuleUrl('ys_invoice_pdf', 'file.ext')`.
* `Core\Field` no longer escapes HTML — rely on Twig auto-escaping and use `|raw` only for intentional markup, never for order or customer data.

## Code conventions

* `declare(strict_types=1);` in every file under `src/`.
* PSR-12. **No leading underscores on methods or properties** — the OXID 6 code is full of them (`_getActShop`, `_setBillingAddressToPdf`, …); drop the prefix when porting.
* Full parameter and return types.
* Reference OXID classes through the unified namespace (`\OxidEsales\Eshop\…`), not the legacy lowercase aliases (`oxorder`, `oxshop`) — those still resolve but are legacy.
* Business logic belongs in services under `src/`, not in the `extend` classes. The model and controller extensions should be thin.

## Verifying changes

There is no test suite on `master` yet — it arrives with #12 (PHPUnit), #13 (Codeception) and #14 (phpcs/phpstan/phpmd). Once present:

```
composer phpunit
composer static      # phpcs + phpstan + phpmd
```

Anything touching PDF output or the admin UI needs checking in a running shop (Docker setup in #1); a green unit test does not prove the export works. The module is admin-only — the relevant screen is Orders → pick an order → Overview.

## Behaviour worth preserving

These exist because of real bug reports (see CHANGELOG 2.1.0 / 2.2.x). Keep them when porting, and cover them with regression tests:

* Delivery address presence is decided by `oxdellname`, not `oxdelsal`; an order with an empty `oxdelsal` must still print its delivery address.
* Cancelled orders (`oxstorno`) zero the delivery and payment costs and get a cancellation marker.
* PDF generation must not fail when the shop logo file is missing.
* Invoice date assignment must handle `oxbilldate` being `NULL` or `''`, not just `0000-00-00` — MySQL 8 strict mode rejects zero dates.

## Claude Code GitHub Action

`.github/workflows/claude.yml` lets you mention `@claude` in an issue or PR comment to have Claude implement changes, review, and open PRs. Two things it needs to actually run:

* **Authentication.** The workflow authenticates with `claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}` — an OAuth token from a Claude Pro/Max subscription, generated locally with `claude setup-token` and stored as the repo secret `CLAUDE_CODE_OAUTH_TOKEN`. (Swap that line for `anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}` if you'd rather bill a metered Console API key.) A run that stays queued or fails to authenticate almost always means this secret is missing.
* **Write permissions.** The `claude` job keeps `contents`/`pull-requests`/`issues: write` plus `id-token: write` so Claude can push a branch and open a PR — do not downgrade these to read-only, or "@claude implement X" can review but not commit.
