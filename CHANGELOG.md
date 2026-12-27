# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.4] — 2026-12-27

Security release. No functional changes and no configuration changes — this release refreshes
the dependency tree on top of 1.2.3 and closes all 39 advisories `composer audit` reported
against it. Upgrading requires no operator action beyond pulling the new image.

### Security

- **symfony/http-foundation 8.2.1 → 8.2.2** (8 advisories) — crafted multipart requests
  creating uploaded files that point to any server file (CVE-2026-149603, high), signed URIs
  altered through ambiguous parameter names (CVE-2026-149628, high), PostgreSQL session
  handler dropping TLS options (CVE-2026-151726, high), clients choosing their IP through
  trusted forwarded headers (CVE-2026-149622, CVE-2026-149602), and three more.
- **symfony/mime 8.2.1 → 8.2.2** (5 advisories) — resource exhaustion through crafted e-mail
  headers and display names (CVE-2026-149604, CVE-2026-149605, CVE-2026-149606, all high),
  mail sent to another domain for addresses with angle brackets (CVE-2026-149607), DKIM
  signature gap (CVE-2026-149608).
- **symfony/mailer 8.2.1 → 8.2.2** — SMTP command injection through bare line feeds
  (CVE-2026-149610, medium), blind copies revealed in S/MIME messages (CVE-2026-151733, low).
- **symfony/http-kernel 8.2.1 → 8.2.2** (8 advisories) — mostly `HttpCache` and `#[Cache]`
  issues, one of them high (CVE-2026-149617).
- **symfony/html-sanitizer 8.2.1 → 8.2.2** (5 advisories) — memory exhaustion on PHP 8.4 and
  higher (CVE-2026-151736, high) and four sanitizer bypasses (low).
- **symfony/routing** and **symfony/error-handler 8.2.1 → 8.2.2** — three routing advisories
  (CVE-2026-149619, CVE-2026-149620, CVE-2026-149621) and repeated exception logging
  (CVE-2026-149630).
- **guzzlehttp/guzzle 8.7.0 → 8.8.1** — `Proxy` request header used as the HTTP proxy on CLI
  application servers (high).
- **kirschbaum-development/eloquent-power-joins 4.3.6 → 4.4.1** — SQL injection through
  operator, aggregation and sort column arguments (high).
- **openspout/openspout 4.33.0 → 4.33.1** — memory exhaustion from crafted spreadsheet files
  (high).
- **nesbot/carbon 3.15.2 → 3.17.0** — quadratic time in `translateTimeString()` (medium) and
  `CarbonInterval::createFromFormat()` (low).
- **league/commonmark 2.10.12 → 2.11.5** — memory exhaustion from crafted Markdown (medium).
- **nette/php-generator 4.2.4 → 4.2.5** — untrusted input printed as code (medium).
- **vite 8.4.6** (development only, not part of the image) — remote code execution through a
  network-exposed dev server (CVE-2026-140097, critical).

### Changed

- laravel/framework 13.49.0, Filament 5.12.7 (published panel assets rebuilt to match),
  Livewire 4.4.13, spatie/laravel-settings 3.10.6; all within the existing constraints.
- The optional `ntfy` Compose profile is pinned to `v2.39.0` instead of `latest`.
- Build and dev toolchain: Node 24 → 26 LTS, Pint 1.33.0, PHPStan 2.4.1, Collision 8.10.0.
- Dependabot now also watches the Docker base images and Compose images.
- The release workflow moves the `latest` image tag only for final releases, no longer for
  release candidates.

### Notes

- Quality gate green: Pint, PHPStan level max, 587 Pest tests (2378 assertions);
  `composer audit` and `npm audit` report no vulnerabilities.

## [1.2.3] — 2026-12-13

Security release. No functional changes and no configuration changes — this release refreshes
the dependency tree on top of 1.2.2 and closes all 27 advisories `composer audit` reported
against it. Upgrading requires no operator action beyond pulling the new image.

### Security

- **Filament 5.12.0 → 5.12.6** (all packages) — mounted-action authorization bypass
  (actions, schemas, tables), RichEditor input allowing JavaScript execution and RichEditor
  attachment authorization bypass (forms), login input disclosing registered e-mail
  addresses and queued e-mail verification of foreign addresses (filament), hidden pivot
  attributes exposed in relationship UI state, formula-injection bypass in exports, CSS
  injection via color palette shades (support), resource exhaustion in notification payloads.
- **laravel/framework 13.44.1 → 13.46.0** (10 advisories, medium) — operator injection in
  two-argument `whereRelation()` / `wherePivot()`, unvalidated `X-Forwarded-Prefix` from
  trusted proxies (URL and HTML injection), open-redirect bypass in
  `RedirectResponse::enforceSameOrigin()`, IP spoofing, memory exhaustion in validation
  message formatting, and three `distinct` validation rule bypass / DoS issues.
- **nesbot/carbon 3.15.1 → 3.15.2** — quadratic time in `isoFormat()` /
  `translatedFormat()` (CVE-2026-141398) and `CarbonInterval::fromString()`
  (CVE-2026-140253), both medium.
- **guzzlehttp/guzzle 8.6.0 → 8.7.0** — response header lines misread as separate headers,
  proxy credentials disclosed to tunneled origins (both low).

### Changed

- The published Filament panel assets under `public/js/filament/` and
  `public/css/filament/` are rebuilt to match 5.12.6.
- Livewire 4.4.12, spatie/laravel-settings 3.10.3, league/csv 9.31.1, Symfony components
  8.1 → 8.2.1; all within the existing constraints.
- Dev toolchain: Larastan 3.16.0, PHPStan 2.4.0.

### Notes

- Quality gate green: Pint, PHPStan level max, 587 Pest tests (2378 assertions);
  `composer audit` and `npm audit` report no vulnerabilities.

## [1.2.2] — 2026-11-26

Maintenance and security release. No functional changes and no configuration changes — this
release refreshes the dependency tree on top of 1.2.0 and closes every advisory `composer
audit` reported against it. Upgrading requires no operator action beyond pulling the new image.

### Security

- **laravel/framework 13.36.0 → 13.44.1** — task output injection via the concurrency
  process driver (CVE-2026-128083, low).
- **livewire/livewire 4.4.7 → 4.4.10** — authorization bypass in `#[Authorize]` via
  reordered parameter keys (GHSA-mhf7-xp6r-6qrc, medium).
- **symfony/http-foundation 8.1.9 → 8.1.12** — `private_ranges` trusted-proxies shortcut
  (CVE-2026-121619), client-chosen host in generated URLs (CVE-2026-135802), path rules
  bypass (CVE-2026-135801), HEAD requests bypassing the `methods` option (CVE-2026-118514).
- **symfony/http-kernel 8.1.9 → 8.1.12** — inline fragments trusting forwarded headers
  (CVE-2026-123339).
- **symfony/mime 8.1.7 → 8.1.12** — e-mail header injection via non-token characters
  (CVE-2026-45070, medium).
- **symfony/routing 8.1.9 → 8.1.12** — host placeholders matching the start of the path
  (CVE-2026-118516).
- **symfony/html-sanitizer 8.1.8 → 8.1.12** — `srcset` not URL-sanitized
  (CVE-2026-121949), narrow meta-refresh matching (CVE-2026-121373),
  `allowLinkHosts()` / `allowMediaHosts()` bypass (CVE-2026-118517).
- **league/csv 9.28.0 → 9.29.1** — denial of service through unbounded buffering in
  `CharsetConverter` (GHSA-m9j4-54gj-jvf8).

### Changed

- **Filament 5.10.2 → 5.12.0** across all packages, with the published panel assets under
  `public/js/filament/` and `public/css/filament/` rebuilt to match.
- spatie/laravel-settings 3.9.0 → 3.10.2, Guzzle 8.2.0 → 8.6.0, Monolog 3.13.0,
  Carbon 3.15.1, Tinker 3.2.0; 85 Composer packages in total, all within the existing
  constraints.
- Dev toolchain: Larastan 3.13.0 → 3.15.0, PHPStan 2.3.1 → 2.3.7, Pint 1.32.3;
  npm: Vite 8.0.16 → 8.3.5. Two `@phpstan-ignore` comments the newer Larastan no longer
  needs were removed from the screenshot seeders.
- `SECURITY.md`: supported versions updated to 1.2.x.

### Notes

- The image also carries the patched PHP base image that the image-only `v1.2.1` tag
  (2026-10-21) shipped without release notes.
- Quality gate green: Pint, PHPStan level max, 587 Pest tests (2378 assertions);
  `composer audit` and `npm audit` report no vulnerabilities.

## [1.2.0] — 2026-10-15

Operator insights. A statistics page shows how many declarations were genuine, suspected or
spam — per day, month, year and all time — and how often the spam sorting erred. It reads
anonymous daily counters that outlive the 7-day purge of confirmed spam. The panel also shows
the running version, with a badge when a newer release exists.

### Added

- **Daily counters** — a `withdrawal_daily_counts` table holds, per receipt day, spam level,
  outcome (no verdict, spam sorted out automatically, spam by the operator, not spam) and
  signal, how many withdrawals there were. It is updated on every submit and every verdict
  change, a withdrawal with several signals counts once per signal, and the purge never takes
  a count away. The counters hold no name, e-mail address or other personal data.
- **Backfill on deploy** — the migration counts every withdrawal that already exists, so the
  confirmed spam rows still waiting for their purge are included. `php artisan migrate`
  (which the container entrypoint runs on every start) does it once; no extra step.
- **Signal filter** — the withdrawals list has a multi-select *Signal* filter. It shows the
  rows that carry at least one of the selected signals, within the active tab.
- **Statistics page** — a *Statistics* entry next to *Withdrawals*: a Today / Month / Year /
  All time switch, tiles for genuine, suspected, spam, auto-sorted, false alarms (spam
  released as "not spam") and missed spam (marked as spam later), a stacked history chart,
  and a per-signal table whose counts open the withdrawals list filtered by that signal and
  period.
- **Version display and update badge** — the logged-in panel shows the running version at the
  foot of the sidebar. Once a day the scheduler asks the public GitHub Releases API for the
  latest stable release (one anonymous request, no instance data); when it is newer, a badge
  links to its release notes. `REVOCO_UPDATE_CHECK=false` opts out. The release image now
  carries its version from the git tag (`REVOCO_VERSION`); an untagged build reports `dev`.

### Changed

- The documentation screenshots (README, landing pages EN/DE) show the current panel: Inbox
  with live preview, Spam tab, signal filter, detail page and the statistics page, taken with
  fictitious data from new, non-shipped screenshot seeders.
- `composer.json` no longer carries a `version` field — the git tag is the one source.

### Upgrade notes

- Migrations run automatically on boot; the new one also counts every existing withdrawal.
- The update badge follows **published GitHub Releases**, not bare tags. Set
  `REVOCO_UPDATE_CHECK=false` for the `app` and `scheduler` services to turn the check off.

## [1.1.0] — 2026-10-15

Spam handling. Bot campaigns that fill the form with strangers' e-mail addresses no longer
turn Revoco into a mail cannon or flood the operator's inbox. The form still never blocks a
submit and stores every declaration — a background score sorts each one into a level, and
the level decides what is sent. See *Spam handling* in the README.

### Added

- **Three spam levels** — *clean*, *suspicious* and *spam*. Clean and suspicious
  declarations get the acknowledgment as before; suspicious ones are flagged in the
  operator e-mail. Spam gets **no acknowledgment, no operator e-mail and no push**.
- **Score engine** with weighted, never-blocking signals: content patterns (random strings,
  a name without a space), a signed render token and the fill time, the honeypot, an
  ancient browser and the per-IP submit rate. A signal that throws is reported and counts
  as not fired — it never costs the submit.
- **Network signals**, resolved locally: country and ASN from the DB-IP Lite databases, a
  country outside the shipping countries (panel setting, default `DE`), the Spamhaus DROP /
  ASN-DROP lists, Tor exit nodes, and networks repeatedly seen in confirmed spam. A daily
  scheduler job (`revoco:network-data:refresh`) refreshes the data; the panel shows its
  status. The IP address is never stored; country, ASN and network name are.
- **Abused-address memory** — addresses of confirmed spam are kept for one year as an
  HMAC-SHA256 hash keyed from `APP_KEY`. A hit alone only makes a declaration suspicious.
- **Auto-sorting** — the honeypot plus a second bot signal (ancient browser, too fast,
  missing or invalid render token, random-string content) stores the declaration as
  confirmed spam right away.
- **Morning digest** at the time set on the notifications page (default 07:00). It covers
  everything since the previous digest, at most 7 days back: unjudged spam and suspicious
  declarations, each with a one-click link, plus a count of the auto-sorted ones.
- **Signed mail links** — "mark as spam" in the operator e-mail, "not spam" in the digest.
  Single-use, valid for 7 days, and they open a confirmation page first, so a mail scanner
  that prefetches a link changes nothing.
- **"Not spam" sends the withheld acknowledgment** once, with the original date and time of
  receipt.
- **Panel**: Inbox and Spam tabs, single and bulk spam / not-spam actions as row icons, the
  verdict and who made it (operator or automatic), and a live preview of the newest
  declaration in the current tab above the list (it follows the hovered or focused row).
- **Retention** — confirmed spam (by the operator or by auto-sorting) is deleted 7 days
  after the verdict. Unconfirmed spam is never deleted automatically.
- **`TRUSTED_PROXIES`** — proxy IPs/CIDRs (or `*`) whose `X-Forwarded-For` is trusted, so
  the per-IP rate and the network signals see the client instead of the proxy.
- German framework messages (validation, pagination, passwords) for the panel and the form.
- The hidden honeypot area asks automated assistants to fill only the visible fields, at a
  human pace; password managers are told to ignore the field.

### Changed

- The immutability rule now allows the spam level, score and verdict to change and confirmed
  spam to be deleted. The content of a declaration (name, e-mail, order, subject, time of
  receipt) is still never edited.
- `docker-compose.yml` passes `APP_URL` to the queue and scheduler services — links in
  queued mails are built there.
- Confirmed spam needs no handling: the "handled" toggle is hidden for it.
- `task check` runs `composer audit` before Pint, PHPStan and Pest; CI fails when the
  published Filament assets drift from the installed package.
- Laravel framework 13.35.0 → 13.36.0, Filament 5.10.0 → 5.10.2 (panel assets republished),
  new dependency `maxmind-db/reader` 1.14; dev: PHPStan 2.3.1, Larastan 3.13.0.

### Upgrade notes

- Migrations run automatically on boot. Then fill the network data once (it refreshes daily
  afterwards):
  `docker compose -f docker-compose.yml exec -u www-data app php artisan revoco:network-data:refresh`
- Behind a reverse proxy, set `TRUSTED_PROXIES` for the `app` service.
- If you run your own compose file, pass `APP_URL` to the queue and scheduler containers —
  otherwise the links in mails point to `http://localhost`.
- Review your privacy policy: Revoco now stores country, ASN and network name per
  declaration and keeps a keyed hash of addresses from confirmed spam for one year.
- Check the digest and the Spam tab now and then: no filter is perfect, and "not spam"
  releases a declaration within the 7 days.

### Notes

- Quality gate green: `composer audit`, Pint, PHPStan level max, 481 Pest tests (1980
  assertions).
- Tested on staging as `1.1.0-rc.1` against the known spam scenarios, including the digest
  and both "not spam" paths (panel and mail link) with real mail delivery.

## [1.0.3] — 2026-10-13

Hotfix for a bot campaign that abused the form with strangers' e-mail addresses.

### Fixed

- **No acknowledgment for spam-flagged submits.** A declaration flagged as spam is still
  stored, and the operator is still notified, but the acknowledgment no longer goes to the
  submitted address — Revoco no longer mails people who never used the form.

### Changed

- Laravel framework 13.32.0 → 13.35.0, Filament 5.8.2 → 5.10.0, Livewire 4.4.5 → 4.4.7;
  dev: Larastan 3.12.2; npm: shell-quote / concurrently and source-map-js 1.2.2.

## [1.0.2] — 2026-09-17

Maintenance release. No functional changes and no configuration changes — this release
reworks the public wording so it no longer implies a legal-compliance guarantee, and
refreshes the dependency tree on top of 1.0.1. Upgrading requires no operator action
beyond pulling the new image.

### Changed

- **Wording without implied compliance guarantees.** README, landing pages (DE/EN),
  changelog and package description were checked against the statute text of § 356a BGB
  and reworded: Revoco provides a technical implementation of the electronic withdrawal
  function, but does not guarantee that using it meets any legal requirement. Claims the
  statute does not support (ad-free acknowledgment *as required by law*, consumer's local
  time, "immutable" proof of receipt, "the only change your shop needs") were removed or
  corrected, and the README gains a *Legal notice* section.
- **`legal-extraction` documentation corrected** — imported imprint/privacy content is
  live immediately (there is no draft state) and must be reviewed in the panel before
  linking to the form.
- README: the `APP_TIMEZONE` default is documented correctly as `Europe/Berlin`.
- `SECURITY.md`: supported versions updated to 1.0.x.
- **Filament 5.7.6 → 5.8.2** across all packages, with the published panel assets under
  `public/js/filament/` and `public/css/filament/` rebuilt to match.
- **Laravel framework 13.26.1 → 13.32.0**, Livewire 4.4.1 → 4.4.5, Symfony components
  → 8.1.5–8.1.7, Guzzle 8.0.2 → 8.2.0, Monolog 3.12.0, Carbon 3.14.0,
  tiptap-php 2.2.0, phpdotenv 5.7.0.
- Dev toolchain: Pint 1.30.5 → 1.32.1, PHPStan 2.2.8 → 2.2.14, Larastan 3.10.0 → 3.12.0,
  Mockery 1.6.15, Laravel Pao 1.1.5.

### Notes

- Quality gate green: Pint, PHPStan level max, 220 Pest tests (714 assertions);
  `composer audit` and `npm audit` report no vulnerabilities.
- Version constraints in `composer.json` and `package.json` are unchanged — this is a
  lockfile refresh.

## [1.0.1] — 2026-08-21

Maintenance release. No functional changes and no configuration changes — this release
only refreshes the dependency tree on top of 1.0.0, closes three high-severity npm
advisories in the build toolchain, and republishes the Filament panel assets to match
the upgraded package. The full quality gate (Pint, PHPStan level max, 220 Pest tests)
is green, and `npm audit` reports zero vulnerabilities.

### Security

- **shell-quote 1.8.4 → 1.9.0** (via `concurrently` 9.2.4) — quadratic-complexity denial
  of service in `parse()` (CWE-407).
- **postcss 8.5.15 → 8.5.25** (via `vite`) — path traversal in source-map auto-loading
  that could expose arbitrary `.map` files (GHSA-r28c-9q8g-f849).
- **nanoid 3.3.16 → 3.3.18** — infinite loop in custom generators when `size` is zero
  (GHSA-2v37-7h3g-55p8).

All three are build-time dev dependencies. None affects the shipped production image,
which contains no Node toolchain.

### Changed

- **Filament 5.6.8 → 5.7.6** across all packages, with the published panel assets under
  `public/js/filament/` and `public/css/filament/` rebuilt to match.
- **Laravel framework 13.19.0 → 13.26.1**, Livewire 4.3.3 → 4.4.1, Symfony components
  8.1.0/8.1.1 → 8.1.2/8.1.4, Carbon 3.13.2, CommonMark 2.10.0.
- **Guzzle 7.13.2 → 8.0.2** (with `promises` 3.0.1, `psr7` 3.0.0, `uri-template` 2.0.0) —
  a transitive major upgrade pulled in by the framework. Revoco calls no Guzzle API
  directly; the ntfy push client goes through Laravel's HTTP client facade.
- Dev toolchain: Pint 1.29.3 → 1.30.5, PHPStan 2.2.2 → 2.2.8, Pest 4.7.5 → 4.7.8,
  PHPUnit 12.5.30 → 12.5.33, Mockery 1.6.14.

### Notes

- Version constraints in `composer.json` and `package.json` are unchanged — this is a
  lockfile refresh, so upgrading requires no operator action beyond pulling the new
  image.
- Operator deployment specifics (real domains, reverse proxy, secrets, brand assets)
  live in a separate private infrastructure repository, never in this public repo.

## [1.0.0] — 2026-07-08

First stable release. Revoco is a self-hosted, single-merchant electronic withdrawal
form for the electronic withdrawal function under German § 356a BGB (mandatory since
2026-06-19) — neutral by default, configurable per `.env`, open source (AGPL-3.0). The
full feature set — form, submit, async acknowledgment/notification mail and ntfy push,
Filament operator backend, DE/EN i18n, operator self-service configuration, and
containerized deployment — was validated across the 0.5.0–0.7.0 pre-releases. This
release stabilizes it as 1.0.0 and adds the two deploy-time authoring skills.

### Added

- **`design-adoption` authoring skill** — a deploy-time Claude-Code skill that scans a
  shop's website, extracts its corporate identity (colours, typography, logo), and
  generates a ready-to-place `--wf-*` brand theme overlay plus a placement report so the
  form mirrors the shop. Backed by the deterministic `revoco:make-theme` Artisan command,
  which emits only known contract tokens and preserves the accessibility invariants.
- **`legal-extraction` authoring skill** — a deploy-time Claude-Code skill that scrapes
  the operator's existing Impressum and privacy-policy pages and loads them into the
  DB/Filament legal settings, via the deterministic `revoco:import-legal` command
  (schema-validated, HTML-sanitized, refuses to clobber reviewed content without
  `--overwrite`). Imported content is live immediately and must be reviewed by the
  operator in the Filament panel.
- Both skills run **at deploy time only** — the AI never touches the running app, and all
  output is meant to be reviewed by the operator.

### Changed

- Dependency refresh: Pest 4.7.5, Laravel Pint 1.29.3, Filament settings plugin 5.6.8.

### Notes

- Operator deployment specifics (real domains, reverse proxy, secrets, brand assets)
  live in a separate private infrastructure repository, never in this public repo.

## [0.7.0] — 2026-07-06

Bug-fix and polish release from the 0.6.0 staging round, ahead of the stable 1.0.0.
It fixes operator notification delivery, adds two rich-editor conveniences, brands the
admin panel, and standardizes the PHP baseline on 8.5. Intended for a second staging
validation in a real environment before 1.0.0.

### Fixed

- **The operator notification e-mail now reaches the operator.** It previously only
  sent when the env-only `MERCHANT_NOTIFICATION_EMAIL` was set (unset on staging → no
  mail). The recipient is now operator-managed on a new **Notifications** settings
  page, decoupled from the mail *from* address (a no-reply may send while alerts go to
  e.g. shop@…), resolved as panel setting → env → imprint e-mail. A **"send test
  e-mail"** action confirms delivery, and the spam verdict now **leads** the subject
  line (`⚠ SPAM-VERDACHT: …`) instead of being appended.
- **Admin panel branding.** The panel showed "Laravel"; it now carries the Revoco
  name, logo (light/dark variants), favicon and page title on every deployment,
  independent of `APP_NAME`.

### Added

- **"Paste HTML" button** in the privacy and imprint-addendum rich editors — opens a
  modal, sanitizes the pasted markup (`Str::sanitizeHtml`) and inserts it, so a law
  firm's HTML privacy policy can be dropped in without fighting the editor.
- **Sticky rich-editor toolbar** — the formatting toolbar stays pinned in view while
  scrolling a long legal text.

### Changed

- **PHP baseline raised to 8.5.** The Dockerfile already ran `php:8.5-fpm-alpine`;
  `composer.json` now requires `^8.5` (with a pinned resolution platform), aligning
  every PHP-version reference.

### Notes

- Pre-release for staging validation before the stable 1.0.0.

## [0.6.0] — 2026-07-05

Feature release ahead of the 1.0 stabilization. Building on the 0.5.0 core-flow
baseline, an operator can now configure the imprint and privacy content in the panel — no
code changes needed — and the project is prepared for public, community use under
AGPL-3.0. This release is intended for staging validation in a real environment before
the stable 1.0.0.

### Added

- **Operator-managed legal content** — § 5 DDG imprint maintained as DB-backed Filament
  settings and served at `/impressum`; imprint core fields (name, address, e-mail) are
  required before the site is considered configured.
- **Per-locale legal fields** — imprint address and legal texts are maintainable per
  language, each field prefixed with its language flag, DST-aware.
- **Unconfigured-content safeguards** — a loud panel banner and a public setup notice warn
  when imprint/privacy content is missing; the banner clears immediately after saving.
- **Operator-managed consumer locales** — the consumer-facing languages are enabled and
  disabled via DB-backed settings.
- **Bilingual landing page** — a GitHub Pages site (German + English) with a curated
  screenshot set.

### Changed

- **Shared footer** — the consumer and legal pages now share one footer (the Design-16
  GitHub source mark); the legacy footer was retired and inline SVGs were extracted into
  reusable icon components.

### Notes

- Public-repository hardening accompanies this release: branch/tag rulesets (PR-only
  `main`, maintainer-only `v*` releases), read-only default workflow permissions, a
  `CONTRIBUTING.md` describing the fork/PR/release workflow, and a fixed scheduled
  `composer audit` (now `--locked`, with auto-closing of its tracking issue).

## [0.5.0] — 2026-06-30

First public release under **AGPL-3.0**. Implements the core flow of the § 356a BGB
electronic withdrawal function (mandatory from 2026-06-19): a consumer submits a
withdrawal declaration, it is stored, and a receipt acknowledgment e-mail plus an
operator notification are sent. Neutral by default, configurable per `.env`.

### Added

- **Withdrawal form** — neutral-first, i18n-ready Blade form (no Livewire); theme via
  `APP_THEME` (`data-theme` token swap), accessibility (ARIA, focus, reduced-motion),
  honeypot anti-spam.
- **Submit & persistence** — `FormRequest` validation of the three mandatory fields only,
  SQLite storage (Europe/Berlin timestamp + consumer locale), success page, soft
  rate-limit + spam flag (signal only — the submit never blocks).
- **E-mails & push** — consumer receipt acknowledgment (§ 356a Abs. 4; deliberately ad-free) and
  merchant notification via SMTP; opt-in, data-minimal ntfy push; all delivered async
  through the database queue so the submit never fails on an external dependency.
- **Operator backend** — Filament panel with a read-mostly `Withdrawal` resource
  (list/search/detail + `handled` triage toggle) behind login; the stored record cannot
  be edited in the panel.
- **Containerization & CI** — multi-stage Dockerfile (php-fpm + nginx, non-root prod),
  generic env-driven Compose, `task` orchestration; GitHub Actions run Pint + PHPStan
  (max) + Pest, and build/smoke-test/push the prod image to GHCR on a `v*` tag.
- **Internationalization** — German + English, in-form flag language switcher (cookie +
  middleware), and per-locale, DST-aware date/timezone in the mails (e.g. `CEST`/`MESZ`).
- **Open source** — AGPL-3.0 licence, an AGPL § 13 source-code link in the form footer
  (`REVOCO_SOURCE_URL`), and neutral public documentation.

### Notes

- Operator deployment specifics (real domains, reverse proxy, secrets, brand assets)
  live in a separate private infrastructure repository, never in this public repo.

[1.2.4]: https://github.com/ChriRas/revoco/releases/tag/v1.2.4
[1.2.3]: https://github.com/ChriRas/revoco/releases/tag/v1.2.3
[1.2.2]: https://github.com/ChriRas/revoco/releases/tag/v1.2.2
[1.2.0]: https://github.com/ChriRas/revoco/releases/tag/v1.2.0
[1.1.0]: https://github.com/ChriRas/revoco/releases/tag/v1.1.0
[1.0.3]: https://github.com/ChriRas/revoco/releases/tag/v1.0.3
[1.0.2]: https://github.com/ChriRas/revoco/releases/tag/v1.0.2
[1.0.1]: https://github.com/ChriRas/revoco/releases/tag/v1.0.1
[1.0.0]: https://github.com/ChriRas/revoco/releases/tag/v1.0.0
[0.7.0]: https://github.com/ChriRas/revoco/releases/tag/v0.7.0
[0.6.0]: https://github.com/ChriRas/revoco/releases/tag/v0.6.0
[0.5.0]: https://github.com/ChriRas/revoco/releases/tag/v0.5.0
