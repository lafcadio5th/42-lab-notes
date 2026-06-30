# Deployment Notes

Deployed on 2026-06-30 via Zeabur CLI.

## Initial deploy

```bash
zeabur template deploy -c GSZA1K \
  -r server-69f476947288e85b945bbbd8 \
  --var PUBLIC_DOMAIN=42notes \
  -i=false
```

> `PUBLIC_DOMAIN` is the Zeabur subdomain prefix (→ `42notes.zeabur.app`), not the custom domain.

## Custom domain

1. Bind domain in Zeabur:

```bash
zeabur domain create \
  --domain notes.the-42-lab.com \
  --id <AFFINE_SERVICE_ID> \
  -y -i=false
```

2. Cloudflare DNS (CNAME, proxied):

| Type | Name | Content | Proxy |
|------|------|---------|-------|
| CNAME | notes | 42notes.zeabur.app | ON |

3. Update AFFiNE server host:

```bash
zeabur variable update --id <AFFINE_SERVICE_ID> \
  -k AFFINE_SERVER_HOST=notes.the-42-lab.com \
  -k AFFINE_SERVER_HTTPS=true \
  -y -i=false

zeabur service restart --id <AFFINE_SERVICE_ID> -y -i=false
```

## Admin setup

1. Open https://notes.the-42-lab.com/admin
2. Sign in with initial admin credentials (from Zeabur service instructions)
3. **Settings → Auth** → disable **Require email verification** (no SMTP configured)
4. **Accounts** → add personal user with real email + password
5. Change admin password and email in admin panel

Get initial credentials:

```bash
zeabur service instruction --id <AFFINE_SERVICE_ID> -i=false
```

## Known issues

### Mobile native app login fails

- Browser (desktop + mobile Safari) works
- Native iOS/Android app may fail at email sign-in (version mismatch, SMTP, Cloudflare proxy)
- **Workaround:** Safari → Add to Home Screen

### Email verification

Without SMTP (`MAILER_*` env vars), verification codes cannot be sent. Either:

- Disable `requireEmailVerification` in admin Auth settings, or
- Configure Gmail SMTP on the AFFiNE Zeabur service

## Resource usage (42 Lab server)

- 4 CPU / 8 GB RAM / ~68 GB disk
- AFFiNE stack uses ~2–3 GB RAM (PostgreSQL + Redis + AFFiNE + migration job)
