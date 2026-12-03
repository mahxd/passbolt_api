# Patches — self-hosted AGPL build with EE plugins unlocked

This fork of [passbolt/passbolt_api](https://github.com/passbolt/passbolt_api) is
**100% upstream code** plus two tiny, documented patches applied **at image build
time** (not committed into the source tree), so weekly upstream syncs stay
conflict-free. The fork lives here to comply with AGPL-3.0 section 13: the
modified source we run is this public repository.

## What is patched

| # | File | Change | Why |
|---|------|--------|-----|
| 1 | `plugins/PassboltCe/Edition/src/Service/EditionManager.php` | `$this->edition = $dto->getEdition();` → `$this->edition = EditionDto::EDITION_PRO;` | The app ships **all** plugins (CE and EE) in every image/package; the edition is a DB-backed value that makes `EditionManager::disableProPluginsIfNotPro()` turn EE plugins (Sso, SsoRecover, MfaPolicies, Tags, ...) off. Forcing PRO lets them load. |
| 2 | `plugins/PassboltEe/Subscription/src/Service/Subscriptions/EeSubscriptionCheckInCommandService.php` | `check()` returns `true` immediately | On PRO edition this service is wired into `InstallCommand` / `MigrateCommand` and **aborts** the command when no subscription key is found. This build ships no key (none exists), so the console would abort and container boot (migrations) would fail. The patch makes it behave exactly like the CE default `DefaultSubscriptionCheckInCommandService` (`return true;`). |

Both patches are 1-line, anchored to upstream v5.18.0 (`BASE_TAG
5.18.0-3-pro-non-root`; repo master files verified byte-identical to the
package). No subscription key is included, generated, or faked — the
Subscription plugin remains enabled and honestly reports "no subscription key"
in the healthcheck (expected, documented failure in our ops docs).

## Why this is safe (verified against the v5 source)

- The `Sso`/`SsoRecover` plugins contain **zero** subscription/license checks —
  only the edition gate and the console check-in reference it.
- `SubscriptionPlugin` wires no request-blocking middleware; the key is only
  consulted by the admin subscription page, one healthcheck item, and the
  check-in service.
- `/etc/passbolt/pro.php` (shipped in the PRO base image) enables every EE
  plugin by default (`passbolt.plugins.sso.enabled=true` etc.), including the
  generic OAuth2/OIDC provider.

## How the image is built

`.github/workflows/build-image.yml` (weekly via `weekly-sync.yml`, or manual):

1. Sync this fork's `master` with upstream (GitHub merge-upstream API).
2. Extract the two target files from the pinned base image
   `passbolt/passbolt:<BASE_TAG>` (Docker Hub).
3. Apply `patches/*.diff` with `patch -p1 --forward` — **if upstream changed
   these files, the build fails loudly** instead of silently corrupting (that
   is the drift check; rebase the diff onto the new version).
4. `php -l` both patched files (inside the base image).
5. `docker build`: `FROM passbolt/passbolt:<BASE_TAG>` + `COPY overlay/` →
   push to `ghcr.io/mahxd/passbolt-sso:<BASE_TAG>` and `:latest` (private).

## License

Upstream is AGPL-3.0-only; this fork and the built image are AGPL-3.0 as well.
Passbolt SA does not support or endorse this build. For a supported Pro
deployment, use an official subscription key and the stock images.
