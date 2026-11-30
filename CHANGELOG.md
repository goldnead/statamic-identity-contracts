# Changelog

## 1.4.0 — 2026-11-30

Minor because the renew page answers 410 instead of 200 when no fresh auto-login link can be issued.

### Fixed

- **Renew no longer says a mail is on its way when none is sent.** When no fresh auto-login link can be issued on renew (auto-login switched off in between, a veto, a missing route), no mail goes out and the page now answers 410 with the `autologin.outdated` view, instead of the "renewed" page. The case is logged as a warning.
- **A failed verification no longer breaks the login.** When an auto-login click logs the person in and marking the address as verified fails, the error is logged and the request still succeeds, instead of answering 500. The address stays unverified.
- **A failed link rewrite no longer empties the mail.** When a `preg_*` call fails (backtrack limit, JIT stack), the mail goes out with its original HTML or text body and a warning is logged, instead of a blank body.
- **Silent failure paths are logged.** Exceptions in the auto-login eligibility check (logged without the email address, the answer stays "no"), a missing Eloquent user model for file-based Statamic users (once per instance), the fallback to `auth.providers.users.model` (once per instance), and an unrecognised subject in `IdentityManager::resolve()` (a notice with the type only, never the value).

### Upgrading

- No migration, no new config key, no Control-Panel bundle change. The only visible response change is the renew page: it answers 410 instead of 200 when no fresh link can be issued. Check this if your own code reacts to that page.

## 1.3.2 — 2026-11-16

### Changed

- The package download no longer contains `art/` and `MARKETPLACE.md` (`export-ignore`). No code change, no migration, no new config key.

## 1.3.1 — 2026-10-23

### Fixed

- **Kill switch no longer breaks mails already sent.** With `autologin.enabled` off, a validly
  signed link used to answer 404. It now redirects to `autologin.login_url` and remembers the
  target as `url.intended`, without logging anybody in. Unsigned or foreign URLs still answer 404.
- `rewriteHtml()` no longer rewrites `data-href`, `:href`, `@href`, `x-bind:href` and similar
  attributes of an anchor, only a real `href` that follows whitespace.

## 1.3.0 — 2026-10-23

### Added

- **Auto login links for mail.** A link in a mail to a page behind the login used to end on the
  login form, with a password nobody ever told the reader. `AutoLogin` now turns such links into
  signed, expiring links that log in exactly the recipient and redirect to the original internal
  path. Mail-rendering addons call `rewriteHtml()` / `rewriteText()` / `linkFor()` before click
  tracking wraps the link.
  - Off by default (`identity-contracts.autologin.enabled`); only paths under
    `autologin.paths` are rewritten and only they are accepted when a link is used. The target
    is always an internal path: no scheme, host, backslash or control character.
  - Never for users with control panel access or a super flag; optional role allowlist and host
    veto callback.
  - The link is bound to a keyed hash of the account's id, address, password hash and remember
    token, so changing any of them ends every link issued earlier. Nothing is stored, so a mail
    scanner opening the link first does not use it up.
  - A different user already logged in is asked before the account is switched (POST with CSRF).
    The session id is regenerated on login. The response is `no-store` with no referrer. Nothing
    is logged. The endpoint is rate limited.
  - An expired link shows a friendly page that offers a fresh link by mail (limited per account
    and hour) or the login. A tampered link answers 403.
  - Optional `verify_email`: sets `email_verified_at` on the first login through a link.
  - Fires `AutoLoginSucceeded` (user and path, never the link).

## 1.2.0 — 2026-08-25

### Fixed

- **An address with an umlaut was not recognised as a contact.** `resolve()` decided whether a
  string was an email address with `filter_var($subject, FILTER_VALIDATE_EMAIL)`, which predates
  RFC 6531 and rejects every non-ASCII character in the local part and the domain alike. So
  `bärbel.öztürk@beispiel.de` — an address every addon in this family stores, mails to, subscribes
  and grants access to — fell straight past the contact branch to the anonymous actor, and the
  bound `ContactLocator` was never asked.

  Nothing failed visibly. The activity row was still written; it simply carried no `contact_uuid`,
  which is exactly the column somebody later filters on to ask "what did this person do?". The
  person's own trail was invisible to the screen built to find it.

  New `Support\EmailShape::plausible()` judges the domain through its punycode form and a Unicode
  local part on its own terms, while still refusing what is genuinely not an address: two at signs,
  a space, angle brackets, a header injection attempt, an over-long envelope. Without `ext-intl` an
  international domain is declined rather than guessed at.

## 1.1.0 — 2026-08-01
### Major changes

- **`Identity::equals()` is now fail-closed.** It previously compared `type` and
  `id` only. Because `id` is `null` for every identity without a durable record
  — including the contact-shaped identity the manager builds from an email string
  when no `ContactLocator` is bound, which is the default — two *different*
  people compared as equal. `IdentityContext::resolve('alice@…')->equals(resolve('bob@…'))`
  returned `true` on a stock install.

  Equality is now only asserted from evidence: a matching `id`, or at least one
  matching join key (`userId`, `contactUuid`, `anonymousId`, `email`) with no
  other mutually-set field contradicting it. **When nothing identifies either
  side the answer is `false`**, so `Identity::anonymous()->equals(Identity::anonymous())`
  is now `false` where it used to be `true`.

  The consumers are an activity ledger, a notification system and a preference
  centre. A wrong "same person" merges real people's data, notifies the wrong
  recipient and exposes someone else's preferences; a wrong "different person"
  only misses a deduplication. Given that asymmetry, unproven equality must read
  as inequality.

  **Check any consumer that deduplicates, groups or authorizes on `equals()`.**
- **Laravel 11 is no longer supported.** `require` is now `^12.0|^13.0`. Every
  `laravel/framework` v11 release (v11.0.0 through v11.55.0) is covered by
  security advisories, so Composer refuses to install the line under its default
  policy — the previous `^11.0` branch of the constraint was unsatisfiable
  rather than merely untested.
- **This package is no longer declared as a Statamic addon.** `type` is now
  `library` and `extra.statamic` is gone. It requires no `statamic/cms`,
  references no Statamic class and has no Control Panel surface, so a Marketplace
  listing would advertise a capability that does not exist. It ships on Packagist
  as a dependency of the addons that need it. No runtime behaviour changes.

### What's fixed

- `@param array<string, mixed> $meta` added to the four `Identity` named
  constructors; only the constructor itself carried the type.
- The `with*()` copy modifiers now pass named constructor arguments instead of
  positional ones, so a future constructor parameter cannot silently shift
  values into neighbouring fields.

### Tooling

- Pint (Laravel preset), PHPStan/Larastan at level 8 with an empty baseline, and
  a `.gitattributes` that keeps tests and tool config out of the published
  package.
- CI now runs PHP 8.2/8.3/8.4 × Laravel 12/13 × prefer-lowest/prefer-stable, plus
  a style and static-analysis job. Previously only PHP was varied.
- `SECURITY.md` added.

## 1.0.0 — 2026-07-26

### Added — identity foundation

- **`Identity` value object.** A readonly bag of scalars (`type`, `id`, `userId`, `contactUuid`, `email`, `name`, `anonymousId`, `meta`) describing *who* did something. Safe to persist and to put on a queue: nothing resolves lazily, so a record stays readable after the underlying model is renamed, merged or deleted. Named constructors for the four built-in types, copy-on-write modifiers, and lossless `toArray()`/`fromArray()` whose keys match the column names a persisting consumer wants.
- **`IdentityContext` facade + `IdentityManager`.** `current()` (never null), `resolve()` for arbitrary subjects, `actingAs()` for jobs and imports that run outside the request that caused them, `withContact()` for CRM enrichment.
- **Four contracts.** `ProvidesIdentity` (host models describe themselves), `IdentityResolver` (teach the manager new subject types), `ContactLocator` (email → CRM contact), `AnonymousIdResolver` (pseudonymous visitor id).
- **Inert defaults.** `NullContactLocator` misses every lookup; `SessionAnonymousIdResolver` reuses the existing session and sets no cookie of its own. Both mean a consumer can always ask, whether or not the application has a CRM or anonymous tracking.
- **`pseudonymised()`** drops `email`, `name` and `meta` while keeping the join keys — the retention/anonymisation primitive for downstream consumers.

### Notes

- Contracts-only package: no migrations, no models, no CP surface. It owns no data, so there is nothing to permission.
- Unrecognised subjects degrade to the fallback instead of throwing. Identity is metadata; a ledger write must never fail because an actor could not be classified.
- Suite green: **26 passed (63 assertions)** — value-object semantics, the full resolution chain, resolver precedence, nested/throwing `actingAs`, auth-guard opt-out, and all four anonymous-id modes.
