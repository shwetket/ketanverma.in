# Publishing ketanverma.in (Sentry's home page and privacy policy)

These files are the whole website. They stay here, in the private `export/` folder, and are copied into a separate
**public** GitHub repository, so the contact email never enters the AKAI repository.

| File | Address |
|---|---|
| `index.html` | https://ketanverma.in/ (forwards to /sentry/) |
| `sentry/index.html` | https://ketanverma.in/sentry/ (the app's home page; Google's verification asks for one) |
| `sentry/privacy/index.html` | https://ketanverma.in/sentry/privacy (in the app's Settings and in Play Console) |
| `CNAME` | tells GitHub Pages the custom domain |
| `.nojekyll` | serves the files as they are |

## 1. The repository (GitHub, about 5 minutes)

1. github.com, New repository: name `ketanverma.in` (any name works), **Public**, no README.
2. Upload every file in this folder except `SETUP.md` (Add file, Upload files; keep the `sentry/` folders). Commit.
3. Settings, Pages: Source **Deploy from a branch**, branch `main`, folder `/ (root)`, Save.
4. Settings, Pages, Custom domain: `ketanverma.in`, Save. (The `CNAME` file already says so.)

## 2. DNS at your registrar (about 5 minutes, then up to a day to take effect)

In the domain's DNS settings, remove any parking `A` record for `@`, then add:

| Type | Host | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | `<your GitHub username>.github.io` |

## 3. HTTPS

Once GitHub's Pages page says the DNS check passed, tick **Enforce HTTPS** (the certificate can take up to an hour).
Then open https://ketanverma.in/sentry/privacy on the phone.

## 4. Verify the domain with Google (needed for OAuth verification)

search.google.com/search-console, Add property, **Domain**, `ketanverma.in`: it gives a `TXT` record to add at the
registrar. Use the same Google account as the Cloud project `sentry-512916`. Also verify it for GitHub (Settings,
Pages, "Verify a domain") so nobody else can point the domain at their repository.

## When the policy changes

Edit `docs/play/privacy-policy/index.html` in AKAI (with `CONTACT_EMAIL`), ask Claude to rebuild these files, and
upload `sentry/privacy/index.html` again.
