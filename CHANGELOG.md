# Changelog

## 0.53.0 - unreleased

The guide follows the security release of Manablox 0.53.0.

- **First setup**: the setup link `/install?token=...` and `SETUP_TOKEN`, in Create your CMS, First sign-in, Going live, the `manablox` command and Troubleshooting.
- **Secrets and the server**: one secret per purpose (`AUTH_SECRET`, `SECRETS_KEY`, `MEDIA_SIGNING_SECRET`, `SITE_SECRET`), what changing each one does (including two-factor sign-in after a new `AUTH_SECRET`), `manablox secrets rotate` and when to run it during an update, `TRUSTED_PROXIES` and `CLIENT_IP_HEADER` behind a proxy, ports on `BIND_ADDRESS`, a public storage URL limited to `assets/`, `NET_ALLOWED_HOSTS`, `MEDIA_MAX_IMAGE_PIXELS` and the GraphQL request limits.
- **Users, roles and accounts**: what you may hand out to others, the owner role, member search, email addresses in live notes, changing your email address with your password and undoing a change, and what an API key can never do.
- **Single sign-on**: the "Verified claim" and "Verified attribute" fields, and administrators, who keep their password.
- **Files**: web pages, scripts and SVG, what opens in the browser, photo metadata and "Keep photo metadata", the pixel limit, and who can open files the website does not show.
- **Moving a space, workflows and webhooks**: credentials that arrive empty, the size limit of an export, assets of other spaces, the "Signing secret" and "Request headers" credentials, workflows that publish, the sender of mail steps, and the size limit of incoming calls.
- **Websites**: `children` with its `limit`, the GraphQL limits and the SDK's `list({ limit: 100 })`, preview with a key, and share links and site passwords signed with `SITE_SECRET`.

## 0.50.0 - unreleased

The first release of the user guide, for Manablox 0.50.0, at https://docs.manablox.io.

- **Getting started**: create a CMS with `manablox create`, sign in, make a first page and show it on a website.
- **Your project**: the files, everyday commands, `.env`, the database, uploads, mail, logs, content types, workflows and webhooks in code.
- **The content model, the admin and the designer**: every screen of the admin, and designing a website without code.
- **Building a website**: the starter website, the SDK, GraphQL, REST, preview and the visual editor, caching and Nuxt.
- **Extending, going live and help**: plugins, field types, workflow actions and hooks; servers, domains, updates, backups and security; the `manablox` command reference, common problems and questions.
- A production image, `ghcr.io/manablox/user-docs`, the site behind nginx.
