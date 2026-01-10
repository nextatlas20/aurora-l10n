# Localization gate policy (2026-Q1)

The gate is applied per locale drop, using the English source catalog in
`catalog/en-US.json` and the Q1 scope in `release/q1-scope.json`.

## In-scope keys
A key in `catalog/en-US.json` is in scope when its prefix is one of the
`key_prefix` values listed in `release/q1-scope.json`. Keys with any other
prefix (currently `widgets.*`) never count toward the Q1 gate.

## Translated keys
A key counts as translated in a drop when both hold:

1. the drop's `messages.json` has a non-empty string for that key, and
2. the value keeps every placeholder that appears in the English source
   string. Placeholders are written as `{name}`.

## Coverage
Coverage is `round(100 * translated in-scope keys / total in-scope keys)`,
rounded to the nearest whole percent.

## Gate status (first matching rule wins)
1. `blocked` - coverage is below 80.
2. `ready` - coverage is 100, the drop manifest names a reviewer, and the
   manifest `sign_off` flag is true.
3. `needs_revision` - any other drop.

## Key gaps
The number of in-scope keys that do not count as translated.
