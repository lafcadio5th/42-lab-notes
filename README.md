# 42-lab-notes

Self-hosted personal knowledge base replacing Notion, powered by [AFFiNE](https://affine.pro).

**Live URL:** https://notes.the-42-lab.com

## Why this exists

Notion Plus subscription ends at end of 2026. This project hosts a private AFFiNE instance for 1:1 meeting notes and personal documentation, with data stored on owned infrastructure.

## Stack

| Component | Details |
|-----------|---------|
| App | AFFiNE (self-hosted CE) |
| Hosting | [Zeabur](https://zeabur.com) on dedicated server **42 Lab** (Tokyo, Alibaba Cloud) |
| Database | PostgreSQL (pgvector) |
| Cache | Redis |
| DNS | Cloudflare (`notes.the-42-lab.com` → Zeabur) |
| Domain | `the-42-lab.com` |

## Zeabur project

- Template: [AFFiNE (GSZA1K)](https://zeabur.com/templates/GSZA1K)
- Region: `server-69f476947288e85b945bbbd8` (42 Lab)
- Fallback URL: https://42notes.zeabur.app

## Access

- **Web:** https://notes.the-42-lab.com
- **Admin:** https://notes.the-42-lab.com/admin
- **Mobile (recommended):** Safari → open URL → Add to Home Screen
- **Mobile App:** Native AFFiNE app + self-hosted URL (known login issues as of 2026-06; browser works)

Credentials are managed in the Zeabur dashboard and AFFiNE admin panel — not stored in this repo.

## Docs

- [Deployment notes](docs/deployment.md)
- [Notion migration guide](docs/notion-migration.md)

## Maintenance

```bash
# List services (requires Zeabur CLI)
zeabur service list --project-id <PROJECT_ID>

# Restart AFFiNE after env changes
zeabur service restart --id <AFFINE_SERVICE_ID> -y
```

AFFiNE image: `ghcr.io/toeverything/affine:stable` — pin version before upgrading in production.

## License

This repo contains documentation only. AFFiNE Community Edition is [MIT licensed](https://github.com/toeverything/AFFiNE).
