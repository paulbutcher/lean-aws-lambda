# Changelog

## [0.7.0] - 2026-12-04

* Breaking: requires lean-json v0.5.0; move to the same json release

## [0.6.2] - 2026-12-03

* Chore: bump dependencies

## [0.6.1] - 2026-11-24

* Chore: bump dependencies

## [0.6.0] - 2026-11-24

* Breaking: `awsLambda-http` requires lean-middleware v0.22.0, lean-routing v0.16.0 and leancrypto v0.5.0; move to the same releases

## [0.5.0] - 2026-11-24

* Breaking: requires Lean v4.36.0 and lean-json v0.4.0; move to the same toolchain and json release

## [0.4.4] - 2026-11-13

* Chore: bump dependencies

## [0.4.3] - 2026-11-03

* Chore: bump dependencies

## [0.4.2] - 2026-10-20

* Chore: bump dependencies

## [0.4.1] - 2026-09-14

* Update dependencies

## [0.4.0] - 2026-08-30

* A runtime API response whose `Content-Length` cannot be read is rejected rather than read to the end of the connection
* `ofHex?` carries a proof that a secret decodes to exactly half as many bytes as its hex text had characters
* The build treats warnings as errors, in both shipping packages and the test package

## [0.3.0] - 2026-08-20

Move to Lean's module system.

## [0.2.0] - 2026-08-20

Switch from `Lean.Data.Json` to the `lean-json` library.

## [0.1.0] - 2026-08-17

Initial release.
