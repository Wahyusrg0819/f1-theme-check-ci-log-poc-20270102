# theme-check CI log visibility PoC

Controlled security-research test for theme-tools `root: ..` handling in CI.

The workflow:

1. writes a runtime-random `canary.liquid` outside the `theme/` directory (token is never printed by the script);
2. runs `@shopify/theme-check-node@4.1.0` on `./theme`.

On the base branch, `theme/.theme-check.yml` is `{}` and the canary is not read.
A pull request may change `theme/.theme-check.yml` to `root: ..`, which makes Theme Check read
`canary.liquid`; the resulting offense message contains the canary token and is printed to the
workflow log.

No secrets are stored in this repository.
