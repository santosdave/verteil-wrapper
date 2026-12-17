# Contributing

Thank you for considering a contribution.

## Reporting a problem

Open an issue at https://github.com/santosdave/verteil-wrapper/issues with the NDC message involved (AirShopping, OrderCreate, ...), the package version, your Laravel and PHP versions, and a redacted request/response if you have one. Never paste live credentials, tokens or order IDs.

## Submitting a change

1. Fork the repository and create a branch from `master`.
2. Run `composer install` and make sure `composer test` passes before and after your change.
3. Add or update tests under `tests/` for any behaviour you change. The `FakeVerteil` double lets you test without credentials.
4. Follow PSR-12 and keep the public API backwards compatible within a major version.
5. Add an entry under "Unreleased" in `CHANGELOG.md`.
6. Open a pull request describing what changed and why.

## Security issues

Please do not open a public issue for a security problem. Email santosdave86@gmail.com instead.
