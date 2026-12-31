# 1.1.15 (2026-12-31)

* add a support page for the iOS app

# 1.1.14 (2026-12-29)

* add a privacy policy page for the iOS app

# 1.1.13 (2026-09-20)

* read the CloudFront distribution id from the stack outputs instead of a secret

# 1.1.12 (2026-09-19)

* deploy the CDK stack from CI on tag, before the site sync
* fix the GitHub Pages build: install `trunk` with `--locked`

# 1.1.11 (2026-09-19)

* missing assets return a real 404 instead of `index.html` with 200

# 1.1.10 (2026-08-15)

* own the site infrastructure in a CDK app under `cdk/`
* origin bucket moves to `emomtimer-us-east-1-504242000181` in `us-east-1`

# 1.1.9 (2026-04-27)

* fix double-tap zoom on iPad button taps

# 1.1.8 (2026-02-23)

* deploy to cloudfront

# 1.1.7 (2026-01-07)

* bug fix timer after resume

# 1.1.6 (2026-01-06)

* performance improvement
* bug fix

# 1.1.1 (2025-11-22)

* liquid glass display

# 1.1.0 (2025-11-22)

* redesign

# 1.0.19 (2025-11-22)

* counting tick smoothness

# 1.0.18 (2025-11-20)

* tick improvements

# 1.0.17 (2025-11-20)

* deployment

# 1.0.16 (2025-11-20)

* deploy from role

# 1.0.15 (2025-11-19)

* fix github pages

# 1.0.14 (2025-11-19)

* implement red and green blinking

# 1.0.13 (2024-11-17)

* accurate timing using date to correct drift

# 1.0.12 (2024-11-16)

* fix decrement to 58 seconds bug

# 1.0.11 (2024-10-31)

* fix: button size

# 1.0.10 (2024-10-31)

* feat: adjust viewport to be dynamic

# 1.0.9 (2024-10-20)

* fix deployment, pages and lint

# 1.0.8 (2024-08-18)

* update dependencies and cleanup

# 1.0.7 (2023-12-20)

* blinked fixes

# 1.0.5 (2023-12-20)

* cleanup minutes handling

# 1.0.4 (2023-12-09)

* cleanup and refactor
* fixing increment and decrement operations
* cleanup around blink


# 1.0.3 (2023-11-19)

* fix deployment url

# 1.0.2 (2023-11-18)
# 1.0.1 (2023-11-18)

* deployment fixes

# 1.0.0 (2023-11-18)

* initial version - works
