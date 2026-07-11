# Changelog

## 1.0.0

Initial release.

- `baseline.yaml`: flutter_lints 6 + curated additions (leaks, async
  correctness, type safety, performance, diff consistency), all at info.
  Generated files excluded from analysis.
- `strict.yaml`: baseline + 21 always-a-bug rules elevated to
  warning/error + `strict-casts` / `strict-inference` / `strict-raw-types`.
- Documented elevation policy and the deliberately-rejected rules list.
