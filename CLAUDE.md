# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Before cross-repo work, read CLAUDE.md and architecture.md in the taliup-agents repo, which is cloned next to taliuphq-modules (../taliup-agents from the main checkout, ~/Sites/Taliup/taliup/taliup-agents on this machine).

## What this is

`taliup/taliuphq-php`: the official PHP SDK (PHP 8.2+, Guzzle 7) for the TaliupHQ API. It is a thin client used by merchants to create hosted checkout sessions and verify webhooks. The API itself lives in TaliupHQ, not here; this repo only wraps endpoints and documents payloads. The README is the public reference for request/response shapes and webhook payloads, so update it alongside any API-facing change.

## Commands

```bash
composer install
./vendor/bin/phpunit                                  # all suites
./vendor/bin/phpunit --testsuite Unit                 # what CI runs on every push/PR
./vendor/bin/phpunit tests/Unit/ClientTest.php        # one file
./vendor/bin/phpunit --filter testConstructorWithValidConfig   # one method
composer validate --strict                            # CI checks this too
```

`phpunit.xml` runs tests in random order and fails on risky tests, warnings, and unexpected output, so tests must be order-independent and must not echo.

### Integration tests

`tests/Integration` hits a real HQ. Tests skip unless `TALIUP_MERCHANT_SITE_ID`, `TALIUP_MERCHANT_SECRET_KEY`, and `TALIUP_BASE_URL` are set, and they deliberately skip when `TALIUP_BASE_URL` points at production (`taliuphq.com`). Never point them at production. CI runs them only on pushes to `master` (the default branch, not `main`), using repo secrets.

## Architecture

- `src/Client.php`: holds credentials and a Guzzle client. Every request goes through `post()`, which sends `X-Merchant-Site-Id` / `X-Merchant-Secret-Key` headers and JSON. Guzzle runs with `http_errors => false`; `parseResponse()` turns any non-2xx into `ApiException` (message from the body's `message` field, the HTTP status, and the decoded body). Transport failures become `ApiException` with status `0`.
- `src/Resources/*`: one class per API area, obtained from the client (`$client->hostedPayments()`). Resource methods are one-liners mapping to an endpoint path (`/hosted-payments/checkout-url`, `/hosted-payments/recurring-checkout-url`, `/hosted-payments/verify-transaction`). No client-side payload validation; the API validates. To add an endpoint, add a method here, a unit test, and a README section/API-reference row.
- `src/Webhook.php`: static, no HTTP. Signature is `sha256=` + HMAC-SHA256 of the raw body with the merchant secret key, compared with `hash_equals`. `constructEvent()` throws `ApiException` (401 bad signature, 400 bad JSON).
- `src/Exceptions/ApiException.php`: the only exception type the SDK throws.
- `examples/`: runnable usage scripts referenced by users; keep them consistent with the README.

Unit tests mock `Client` with Mockery and assert the exact path and payload passed to `post()` (see `tests/Unit/HostedPaymentsTest.php`). `Client` builds its Guzzle instance internally, so `tests/Unit/ClientTest.php` replaces the private `$http` property with a Mockery Guzzle mock via reflection.
