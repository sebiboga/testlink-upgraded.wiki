# TestLink Login / Logout — Modernized Screen

The Login screen is a redeveloped, modern screen for authenticating users into TestLink.
It replaces the legacy login page with a clean HTML+JavaScript interface backed by its own
BFF (Backend-for-Frontend) API for authentication.

**Path:** entry point `login.php` (renders the modern page)
**URL:** `gui/templates/auth/login.html`
**BFF:** `api/auth/index.php`
**Ref:** Tracking issue [#775](https://github.com/sebiboga/testlink-upgraded/issues/775)

![Login screen](Login-Screen.png)

## Screen Layout

The modern login is a single-page Dashio-styled card:

| Section | Description |
|---------|-------------|
| Heading | TestLink logo + "TestLink Sign In" |
| Fields | User ID + Password (localized placeholders) |
| Action | "SIGN IN" button |
| OAuth row | Optional provider buttons (shown only when configured) |
| Footer | "New user?" / "Lost password?" links + "Secure login" note |

## Sign In

Enter your User ID and Password and click **SIGN IN**. The page submits to the BFF
`POST /api/auth/login` over AJAX. On success the BFF creates the server-side session
(reusing the legacy `doAuthorize()` engine) and redirects the browser to the TestLink main
page (`index.php?caller=login`) or to a requested destination.

## Authentication feedback

The page surfaces both pre-login notes and live authentication errors:

| State | Behavior |
|-------|----------|
| `note=logout` | Blue info banner "You have been logged out." |
| `note=expired` | Blue info banner "Session expired. Please log in again." |
| Wrong credentials | Red error "Invalid login or password."; password cleared |
| Empty fields | "Please enter both user ID and password." |

![Logged out banner](Login-Logout-Note.png)

## Self-registration & lost password

- **New user? Create account** → `/gui/templates/auth/firstLogin.html` (modern sign-up form,
  `POST /api/auth/signup`).
- **Lost password?** → `/gui/templates/auth/lostPassword.html` (modern reset form,
  `POST /api/auth/reset`).

![Login screen with sign-up / lost-password links](issue-1338-login-signup-links.png)

The links carry **absolute** hrefs because the login page is served via `readfile()` at
`/login.php` as well as directly at `/gui/templates/auth/login.html` — a relative href would
resolve against `/` in the first context and 404. Fixed in
[#1338](https://github.com/sebiboga/testlink-upgraded/issues/1338); the sign-up flow was
verified end-to-end (new user created via `POST /api/auth/signup`, redirect back to login with
`note=first` banner).

## OAuth

When OAuth servers are configured and enabled, the card shows provider buttons; the BFF
`GET /api/auth/config` returns the enabled provider list.

## Logout

The navigation "Logout" link calls `logout.php`, which destroys the session and redirects to
`login.php?note=logout` (modern login with "You have been logged out." banner).

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/auth/config` | Public login-form config (self-signup, OAuth, pwd max len, sso flags) |
| GET | `/api/auth/check` | Session validity + current login |
| POST | `/api/auth/login` | Authenticate (form-encoded or JSON), creates session on success |
| POST | `/api/auth/logout` | Destroy the session |

All `POST` routes are protected by the shared same-origin CSRF guard (`_guard.php`).

## i18n

All labels, placeholders, links and messages use client-side `TLi18n` keys under the
`auth.*` namespace, present in all 10 locale bundles.

_TestLink 2.0.1 · Login/Logout screen · Refs #775_
