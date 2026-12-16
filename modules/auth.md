---
description: >-
  This module provides a user login/logout system as well as administrative
  utilities for managing a site's users.
---

# Auth

Auth owns users, groups, sessions, and everything about signing in and out. It provides password login, registration, password reset, and the admin screens for managing accounts.

## Ways to sign in

| Method | Notes |
| --- | --- |
| Password | Email or username, depending on `APP_NATIVE_LOGIN_USING` |
| [Passkeys](auth/passkeys.md) | WebAuthn; enable with `AUTH_PASSKEYS_ENABLED`. A fingerprint, face, screen lock, or security key instead of a password |

For a second step after password login, see [Multi-Factor Auth](multi-factor-auth/). A user-verified [passkey](auth/passkeys.md) login satisfies that second step on its own.

## Protecting against brute force

Failed logins are counted per user. After five, the account is locked out for five minutes, and every attempt is delayed briefly to make guessing expensive. A captcha can be required on the login, registration, and password reset forms under _Settings → Auth: Login_, _Auth: Registration_, and _Auth: Password Reset_.

## Housekeeping

Auth ships several cleanup routines. See [Housekeeping](auth/housekeeping.md).

## Console

Auth provides commands for creating super users, resetting passwords, generating access tokens, and processing user imports. See [Console](auth/console.md).

