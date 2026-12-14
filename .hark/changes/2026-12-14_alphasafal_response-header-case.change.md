---
title: "`StripeResponse.request_id` and `idempotency_key` and the `Stripe-Should-Retry` retry decision now read response headers whatever their case, so a custom `HTTPClient` that returns a plain dict with canonical header names (`Request-Id`, `Stripe-Should-Retry`) works like the built-in clients"
semver_level: patch
---
