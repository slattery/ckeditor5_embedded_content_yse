# PLAN: Drupal 11 / PHP 8.4 upgrade for `ckeditor5_embedded_content_yse`

> Generated 2026-12-24 from the scans in the workspace's `INPROGRESS/scans/ckeditor5_embedded_content_yse/` (phpstan level 2 + deprecations, phpcs Drupal/DrupalPractice/PHPCompatibility, rector dry-run, PHP 8.4 lint, Composer resolution and a Kernel install/uninstall smoke test on Drupal 11.5.1; 10.6.24 results are kept for reference only). **Target: Drupal `^11.5` only, released as `v3.0.0`.** This file is a plan only. No code was changed. Overall programme: `INPROGRESS/D11 UPGRADE TRACKER.md`.

## 1. Summary

- **What it does:** Provides example plugins for Ckeditor5 embedded content.
- **Size:** ~426 lines of PHP (excluding tests) → **M**
- **Risk:** High
- **Execution wave:** Wave 3 (contrib-heavy)

## 2. Current state

| Item | Value |
|---|---|
| `core_version_requirement` | `^9 || ^10` |
| info.yml `version:` | `(none)` (becomes `v3.0.0`) |
| Latest git tag | `v1.0` |
| composer.json `require` | `{}` |
| info.yml dependencies | `ckeditor5_embedded_content` |
| Composer resolve on D11.5 | resolves |
| Composer resolve on D10.6 (reference only) | resolves |
| Install smoke `ckeditor5_embedded_content_yse` D11.5 / D10.6 (reference) | **FAIL** / FAIL |
| Uncommitted in working tree | none (ignoring `.DS_Store`) |

Smoke-test failures (the harness forces `core_incompatible: FALSE`, so these are code/config problems, not the version constraint; a failure on both cores is pre-existing):

- `ckeditor5_embedded_content_yse` on D11.5: `Drupal\Core\Extension\MissingDependencyException: Unable to install modules: module 'ckeditor5_embedded_content_yse' is missing its dependency module embedded_content.`
- `ckeditor5_embedded_content_yse` on D10.6: `Drupal\Core\Extension\MissingDependencyException: Unable to install modules: module 'ckeditor5_embedded_content_yse' is missing its dependency module embedded_content.`

## 3. Target

- `core_version_requirement: ^11.5`
- PHP 8.3 and 8.4: no deprecations under `php -l` / PHPCompatibility `testVersion 8.3-`
- phpstan level 2 with deprecation rules: **0 errors** (other than justified ignores)
- phpcs `Drupal,DrupalPractice`: **0 errors**; remaining warnings listed and justified
- info.yml `version: v3.0.0`; released as tag `v3.0.0`
- Installs and uninstalls cleanly on D11.5; existing tests pass
- Drupal 10 is **out of scope**: no `DeprecationHelper` BC wrappers; call the D11 APIs directly
- Hooks may stay procedural; converting to `#[Hook]` classes is optional and not required for 3.0.0

## 4. Blockers

- **Contrib blocker (resolved by rename):** `drupal/ckeditor5_embedded_content` has **no D11 release** (latest 2.0.2: `^9 || ^10`). Its successor is **`drupal/embedded_content` 2.0.4** (`^9 || ^10 || ^11`). (For reference, it also fails to install on D10.6 because 2.0.2 itself depends on `drupal:embedded_content`.)
- Sites must switch modules: enable `embedded_content`, re-save CKEditor 5 text-format toolbars (button IDs may change), then uninstall `ckeditor5_embedded_content`. Needs a site-level migration note in README.

## 5. Required changes

### 5.1 `info.yml` and `composer.json`

- [ ] `core_version_requirement: ^11.5`
- [ ] `version: v3.0.0` (set by hand; replaces the tagbump step)
- [ ] dependencies: `embedded_content:embedded_content` (replaces `ckeditor5_embedded_content`).
- [ ] composer.json `require`: `"drupal/core": "^11.5"`; `"drupal/embedded_content": "^2.0.4"`; `"php": ">=8.3"`
- [ ] composer.json currently has an empty `require`, so add the entries above (the type stays `drupal-custom-module`).

### 5.2 Deprecations (Drupal core / contrib)

phpstan reports no deprecated API usage.

### 5.3 PHP 8.4

No PHP 8.4 deprecations found by `php -l` (8.4.29), phpstan or PHPCompatibility.

### 5.4 Repo-specific fixes (manual)

- [ ] Namespace rename in all three plugins (src/Plugin/EmbeddedContent/{AlertBlock,CallToAction,Tweet}.php): `Drupal\ckeditor5_embedded_content\EmbeddedContentInterface|EmbeddedContentPluginBase` → `Drupal\embedded_content\…` (same class names). This clears all 38 phpstan errors (unknown parent class → undefined `$configuration`).
- [ ] Check the `@EmbeddedContent` annotation class namespace in embedded_content 2.x and update the plugin docblocks; consider adding PHP attributes if 2.x provides them.
- [ ] Update `ckeditor5_embedded_content_yse.libraries.yml` dependency names if they reference `ckeditor5_embedded_content/*` libraries.

### 5.5 Other phpstan findings

Total **23** at level 2: 0 deprecation, 0 PHP 8.4, 4 unknown class/function or wrong arg count, 15 type-narrowing (undefined method/property on an interface, possibly undefined variable), 0 DI style (`\Drupal` in classes, `new static`), 4 other.

Unknown class/function or wrong argument count (fix all of these):

```
src/Plugin/EmbeddedContent/AlertBlock.php:19:Class Drupal\ckeditor5_embedded_content_yse\Plugin\EmbeddedContent\AlertBlock extends unknown class Drupal\ckeditor5_embedded_content\EmbeddedContentPluginBase. [identifier=class.notFound]
src/Plugin/EmbeddedContent/CallToAction.php:19:Class Drupal\ckeditor5_embedded_content_yse\Plugin\EmbeddedContent\CallToAction extends unknown class Drupal\ckeditor5_embedded_content\EmbeddedContentPluginBase. [identifier=class.notFound]
src/Plugin/EmbeddedContent/StyledList.php:18:Class Drupal\ckeditor5_embedded_content_yse\Plugin\EmbeddedContent\StyledList extends unknown class Drupal\ckeditor5_embedded_content\EmbeddedContentPluginBase. [identifier=class.notFound]
src/Plugin/EmbeddedContent/Tweet.php:18:Class Drupal\ckeditor5_embedded_content_yse\Plugin\EmbeddedContent\Tweet extends unknown class Drupal\ckeditor5_embedded_content\EmbeddedContentPluginBase. [identifier=class.notFound]
```

- [ ] Fix type-narrowing findings with `instanceof` guards or `@var` tags; don't widen signatures.
- [ ] DI-style findings (`\Drupal` calls in classes, `new static()`): inject services where cheap, otherwise accept and list in `phpstan.neon` ignoreErrors with a reason.

### 5.6 Coding standards (phpcs)

**5 errors, 1 warnings**; phpcbf can fix **5** automatically. Top sniffs:

| Count | Sniff |
|---:|---|
| 4 | `Squiz.WhiteSpace.OperatorSpacing.SpacingAfter` |
| 1 | `DrupalPractice.InfoFiles.NamespacedDependency.NonNamespaced` |
| 1 | `Drupal.Files.EndFileNewline.NoneFound` |

- [ ] Run `phpcbf` first, then fix the rest by hand.
- [ ] `Drupal.InfoFiles.AutoAddedKeys.Version` (if reported) is an **accepted exception**: the `version:` key is kept on purpose (`v3.0.0` now; `tagbump.sh` uses it for later patch releases).
- [ ] `Drupal.Files.TxtFileLineLength` hits in `.md` files are low priority; wrap README/docs at 80 chars when convenient.

### 5.7 Rector (dry run)

No changes proposed.

## 6. Verification

Run from the harness root (`~/d11-harness`); the shared configs live in the workspace's `INPROGRESS/qa/`.

```bash
/workspace/INPROGRESS/qa/scan.sh ckeditor5_embedded_content_yse     # re-runs lint, phpstan, phpcs, rector into INPROGRESS/scans/ckeditor5_embedded_content_yse/
/opt/qa/stan/vendor/bin/phpstan analyse -c /workspace/INPROGRESS/qa/phpstan.neon --autoload-file vendor/autoload.php web/modules/custom/ckeditor5_embedded_content_yse
/opt/qa/coder/vendor/bin/phpcs --standard=/workspace/INPROGRESS/qa/phpcs.xml /workspace/ckeditor5_embedded_content_yse
SMOKE_MODULES=ckeditor5_embedded_content_yse vendor/bin/phpunit -c phpunit.xml web/modules/smoke_harness/tests
```

- [ ] phpstan: 0 errors; phpcs: 0 errors; `php -l` clean on 8.4
- [ ] Composer resolves `slattery/ckeditor5_embedded_content_yse:dev-d11` in the D11 harness
- [ ] Smoke install/uninstall passes on D11.5
- [ ] Manual check: In a CKEditor 5 text format, insert each embedded content type (Alert, CTA, Tweet), save, and verify front-end render.

Harness caveat: the container's SQLite is 3.40.1, below D11's 3.45 minimum, so the D11 harness has a **harness-only** patch to `SQLITE_MINIMUM_VERSION`. Do the final manual check on a real D11 site (MySQL/MariaDB).

## 7. Release

1. Do the code changes above on this `d11` branch (this PLAN.md is its first commit), including `version: v3.0.0` in info.yml.
2. From the host: `git push -u origin d11`, open a PR against `main`, review, and merge.
3. **Do not run `tagbump.sh` for this release** (it only bumps the patch number). Tag by hand on `main` after the merge: `git tag -a v3.0.0 -m "version v3.0.0: Drupal ^11.5" && git push origin v3.0.0`.
4. `tagbump.sh` resumes for later fixes (`v3.0.0` → `v3.0.1`, …). Sites still on Drupal 10 must stay on the v1.0 line.
