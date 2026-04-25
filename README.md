<!-- markdownlint-disable MD033 MD041 -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/oistechnologies/bx-Blogger/main/includes/public/branding/logo-dark%402x.png">
    <img alt="bx-Blogger" src="https://raw.githubusercontent.com/oistechnologies/bx-Blogger/main/includes/public/branding/logo-light%402x.png" width="420">
  </picture>
</p>

<p align="center"><em>Write → Share → Inspire</em></p>
<!-- markdownlint-enable MD033 MD041 -->

# bx-Blogger Quick Start

A clean, minimal Docker deploy template for [bx-Blogger](https://github.com/oistechnologies/bx-Blogger) — the self-hosted blog and CMS built for developers. This repo contains **no application code**; it pulls the published `ghcr.io/oistechnologies/bx-blogger` image and wires it up with MySQL, persistent volumes, an optional reverse-proxy network, and a one-click GitHub Actions deploy.

Fork this template, fill in `.env`, point a proxy at port 8080 (or publish ports directly), and you're publishing.

---

## Super quick start

For the impatient. Five steps to a running blog on a Docker host you already have.

```bash
# 1. Fork or clone this repo
git clone https://github.com/your-org/your-site.git
cd your-site

# 2. Copy the env template + fill in the required values (DB passwords,
#    APP_KEY, APP_URL, SMTP credentials).
cp .env.example .env
$EDITOR .env

# 3. Bring the stack up. First boot pulls the product image + initializes
#    the MySQL volume — give it a minute on a fresh host.
docker compose up -d

# 4. Run database migrations (idempotent — safe to re-run).
docker compose exec app box migrate up

# 5. Visit your APP_URL and log in with the admin account printed in:
docker compose logs app | grep -i 'admin seed'
```

That's it. The deeper configuration sections below cover storage backends, AI features, email, themes, the CI deploy workflow, and how to run without a GitHub-hosted runner.

---

## What's in this repo

| File | Purpose |
| --- | --- |
| `docker-compose.yml` | App + MySQL stack, persistent volumes, NPM proxy network membership |
| `.env.example` | Annotated template for `.env` — every env var the product reads, with comments and provider-specific examples |
| `.gitignore` | Keeps `.env` and bind-mount data directories out of source control |
| `.github/workflows/deploy.yml` | Self-hosted-runner deploy workflow (rsync → pull → up → migrate → fwreinit) |
| `LICENSE` | MIT, matching bx-Blogger's |

There is **no application source** in this repo. The product image — built and published by the [bx-Blogger product repo's CI](https://github.com/oistechnologies/bx-Blogger/actions) — is what actually runs. Pin a specific version with `RELEASE_TAG` in `.env`. You can view all the published image versions, tags, and digests at the [GHCR package page](https://github.com/oistechnologies/bx-Blogger/pkgs/container/bx-blogger).

The image is public — no GitHub auth required to `docker pull`. Common tags:

- `latest` — moves with every successful build on `main`
- `v0.1.0`, `v0.1.1`, … — immutable semver release tags (recommended for prod)
- `sha-<commit>` — every build also publishes a SHA-pinned tag for surgical rollback

---

## Configuration

Every runtime knob is in `.env`. The annotated template walks through each section; this README adds the *why* and links to per-feature deep dives in the product repo.

### App identity

| Key | Required? | Notes |
| --- | --- | --- |
| `APPNAME` / `APP_NAME` | yes | Logical name for the install — appears in admin breadcrumbs, email subjects, OG cards. |
| `APP_KEY` | **yes** | ColdBox reinit password. `openssl rand -hex 16`. Blank disables `/fwreinit`. |
| `APP_URL` | yes | Canonical URL (e.g. `https://example.com`). Used to build absolute links in emails, share previews, sitemaps, OG metadata. |
| `APP_TIMEZONE` | yes | IANA tz name. Drives container clock + JVM tz + MySQL session tz. Pick one. |
| `ENVIRONMENT` | recommended | `production` enables a few prod-only behaviors (e.g. error reporter rate-limiting, JSON logs). |

### Database

`docker-compose.yml` ships a MySQL 8.4 sidecar by default. The `MYSQL_DATABASE` / `MYSQL_USER` / `MYSQL_PASSWORD` env vars seed the database on first volume init. **Once the volume exists, changing these names won't take effect** — back up first if you have data to preserve.

To point at an external MySQL instead (RDS, managed MySQL, etc.):

1. Remove the `mysql:` service from `docker-compose.yml`.
2. Remove the `depends_on:` block from the `app` service.
3. Set `DB_HOST` / `DB_PORT` / `DB_DATABASE` / `DB_USERNAME` / `DB_PASSWORD` in `.env` to your external instance's values.

The product expects MySQL 8.x (uses JSON columns + window functions in places).

### SMTP — outbound mail

bx-Blogger uses [cbmailservices](https://coldbox-mailservices.ortusbooks.com/) under the hood; any SMTP provider works. The `.env.example` calls out the most common ones:

| Provider | `SMTP_HOST` | `SMTP_PORT` | Auth |
| --- | --- | --- | --- |
| AWS SES | `email-smtp.<region>.amazonaws.com` | 587 | IAM SMTP credentials |
| SendGrid | `smtp.sendgrid.net` | 587 | username = `apikey`, password = the API key |
| Mailgun | `smtp.mailgun.org` | 587 | Mailgun SMTP credentials |
| Postmark | `smtp.postmarkapp.com` | 587 | server token used for both username and password |
| Self-hosted Postfix | your.mail.host | 587 | as configured |

`SMTP_ENCRYPTION=tls` is right for port 587 (STARTTLS). Use `ssl` for the legacy port 465. `MAIL_FROM_ADDRESS` is the From line on every outbound message.

### Trusted proxies

When the app runs behind a reverse proxy (NPM, Cloudflare Tunnel, Traefik, anything that terminates TLS in front), `TRUSTED_PROXIES` controls which `X-Forwarded-For` headers the app honors. List CIDR ranges, comma-separated:

```env
# NPM on the same Docker host (typical)
TRUSTED_PROXIES=172.16.0.0/12,10.0.0.0/8

# Behind Cloudflare — add Cloudflare's IPv4 ranges:
#   https://www.cloudflare.com/ips-v4
TRUSTED_PROXIES=172.16.0.0/12,10.0.0.0/8,173.245.48.0/20,103.21.244.0/22,103.22.200.0/22
```

If you publish ports directly with no proxy in front, an empty `TRUSTED_PROXIES` is fine — the client IP will read straight from the TCP connection.

---

## Storage

bx-Blogger uses [cbfs](https://github.com/coldbox-modules/cbfs) for two pluggable disks:

- **`media`** — every user upload (post images, profile photos, theme assets).
- **`og`** — auto-generated OpenGraph share cards (1200×630 PNGs, one per post version).

Both default to a **Local** disk under `/app/includes/public/{media,og}` inside the container, bind-mounted from the deploy host so files survive image pulls. That's fine for low-traffic sites; for anything with real traffic, point at S3-compatible storage.

> **Important.** The product reads only `S3_*` environment variables for active S3 configuration. The `CBFS_MEDIA_*` / `CBFS_OG_*` prefixes are NOT read except for the optional `CBFS_MEDIA_DISK_PATH` / `CBFS_OG_DISK_PATH` overrides used in Local mode. Use `S3_*` in your `.env`.

### Option A — Local disk (default)

Leave `S3_BUCKET_MEDIA` blank in `.env`. The compose file bind-mounts `./media` and `./og` from the deploy host into the container. To put them on a NAS mount or a separate SSD, set `MEDIA_HOST_PATH` and `OG_HOST_PATH` to absolute paths.

### Option B — AWS S3

Standard AWS S3 with virtual-hosted URLs. Bucket layout: one bucket for `media`, optionally a second for `og`. IAM user with `s3:GetObject + s3:PutObject + s3:DeleteObject + s3:ListBucket` scoped to the bucket(s). Make the bucket public-read or front it with CloudFront (and set `S3_PUBLIC_URL` to the CDN host).

```env
S3_BUCKET_MEDIA=your-site-media
S3_REGION=us-east-1
S3_ENDPOINT=https://s3.us-east-1.amazonaws.com
S3_ACCESS_KEY=AKIA...
S3_SECRET_KEY=...
S3_URL_STYLE=virtual
S3_PUBLIC_URL=https://your-site-media.s3.us-east-1.amazonaws.com
S3_FORCE_HTTPS=true
```

Operator runbook: [S3-BACKUP-SETUP.md](https://github.com/oistechnologies/bx-Blogger/blob/main/docs/operators/S3-BACKUP-SETUP.md).

### Option C — Backblaze B2

Cheaper than AWS S3, with no egress fees to Cloudflare. The region is part of the endpoint hostname; `S3_URL_STYLE` MUST be `path`. Create an Application Key scoped to the bucket in the B2 console.

```env
S3_BUCKET_MEDIA=your-site-media
S3_REGION=us-west-004
S3_ENDPOINT=https://s3.us-west-004.backblazeb2.com
S3_ACCESS_KEY=YOUR_B2_KEY_ID
S3_SECRET_KEY=YOUR_B2_APPLICATION_KEY
S3_URL_STYLE=path
S3_PUBLIC_URL=https://f004.backblazeb2.com/file/your-site-media
S3_FORCE_HTTPS=true
```

Operator runbook: [BACKBLAZE-B2.md](https://github.com/oistechnologies/bx-Blogger/blob/main/docs/operators/BACKBLAZE-B2.md).

### Option D — other S3-compatible providers

Cloudflare R2, DigitalOcean Spaces, Wasabi, MinIO, and others all use the same `S3_*` env block with provider-specific endpoint, region, and `S3_URL_STYLE` values. Per-provider snippets: [S3-COMPATIBLE-PROVIDERS.md](https://github.com/oistechnologies/bx-Blogger/blob/main/docs/operators/S3-COMPATIBLE-PROVIDERS.md). Self-hosting MinIO as your S3 backend: [MINIO-SELF-HOSTED.md](https://github.com/oistechnologies/bx-Blogger/blob/main/docs/operators/MINIO-SELF-HOSTED.md).

### Off-host database backups

Independent of media storage: setting `BACKUP_S3_BUCKET` enables nightly off-host SQL dumps via the `BackupDatabaseJob`. Typically this points at a *different* bucket (or even a different provider) so a compromise of one doesn't expose the other. See the dedicated `BACKUP_S3_*` block in `.env.example`.

---

## AI authoring (optional)

bx-Blogger ships AI-assisted authoring features in the post editor. **All are off by default.** Flip them on by setting `AI_ENABLED=true` (text features) and/or `AI_IMAGE_ENABLED=true` (image generation) in `.env` and providing a provider key.

### What's included

- **Generate Draft from Idea** — type a one-line concept, get a starting draft you can edit, restructure, or scrap. Useful for breaking through a blank page.
- **Review and Suggest** — runs your draft past a model that returns structured suggestions for clarity, grammar, style, and structure. Each suggestion is one click to accept or dismiss in-line.
- **Generate Excerpt from Body** — summarize a post body into a publish-ready excerpt without leaving the editor.
- **Generate Featured Image** — generate editorial-style images for the featured slot from a text prompt.

System prompts for every feature are admin-editable from `/admin/ai-prompts`. You don't need to commit prompt changes — they live in the database.

### Enabling text features

```env
AI_ENABLED=true
AI_PROVIDER=openrouter
AI_API_KEY=sk-or-v1-...
AI_MODEL=qwen/qwen-turbo
AI_SITE_URL=https://your-domain.com
AI_APP_NAME=your-site
AI_DEFAULT_MONTHLY_TOKENS=50000
```

Supported `AI_PROVIDER` values: `openrouter`, `openai`, `anthropic`, `google`, plus `mock` (deterministic canned responses for testing — no network calls). Set the model slug for your chosen provider in `AI_MODEL`. `AI_SITE_URL` and `AI_APP_NAME` are OpenRouter-specific routing headers; harmless for the others.

### Enabling image generation

Independent of text AI; you can have one without the other.

```env
AI_IMAGE_ENABLED=true
AI_IMAGE_PROVIDER=openrouter
AI_IMAGE_API_KEY=sk-or-v1-...
AI_IMAGE_MODEL=google/gemini-2.5-flash-image
AI_IMAGE_VARIANTS_PER_REQUEST=4
AI_DEFAULT_MONTHLY_IMAGES=20
```

### Cost guardrails

Per-user monthly token + image quotas (`AI_DEFAULT_MONTHLY_TOKENS` / `AI_DEFAULT_MONTHLY_IMAGES`) are enforced by `AiUsageService`. Per-user usage is visible on the admin dashboard.

### Picking a provider

[OpenRouter](https://openrouter.ai/) is the most flexible for getting started — one API key gives you access to hundreds of models from every major vendor, with usage analytics and bring-your-own-key options. OpenAI / Anthropic / Google direct integrations are also supported when you'd rather avoid the OpenRouter middleman.

---

## Themes

Three themes ship inside the product image:

| Slug | Look | Notes |
| --- | --- | --- |
| `bx-blogger-default` | Clean, responsive, Bootstrap 5 | The default — neutral grays, sans-serif, suits most blogs |
| `bx-blogger-magazine` | Warmer palette, serif headings, hero-card home layout | Editorial / publication feel |
| `bx-blogger-fallback` | Vanilla Bootstrap 5 from CDN, no build step | Always installed; activated automatically when the configured active theme can't be resolved (e.g. you removed its files). Never delete this. |

### Customizing without code

Every theme exposes a set of admin-editable options at `/admin/themes/{slug}/options`. Common knobs across the three:

- **Site title** in the top bar (falls back to the site-wide name from System Settings)
- **Top-bar logo image** — upload from the media library; renders to the left of the title
- **Top-bar title color** — separate light-mode and dark-mode pickers
- **Posts per page** on the blog index
- **Footer brand toggle** + a custom footer text alternative
- **RSS / Authors / Categories / Tags links** — independent toggles for each menu/footer slot

All option changes write to the database — no rebuild, no commit, no redeploy.

### Building a custom theme

For visual changes beyond what the option panel exposes, the path forward is to copy one of the shipped themes and customize it. Today this requires either:

1. **Forking the product repo** and adding your custom theme under `themes/your-theme/`. The product CI builds a new image with your theme baked in, and you point `RELEASE_TAG` at your fork's image.
2. **Sidecar image layer** that copies your custom theme into a child image based on `ghcr.io/oistechnologies/bx-blogger`. More work to set up; cleaner separation between product upgrades and your theme.

A "mount your own theme via volume" path is on the roadmap; until then, the two options above are the supported ways. Each shipped theme's `theme.json` is the schema for what's customizable — copy it as the starting point.

After making changes, run **System Settings → Themes → Reload from disk** in the admin to refresh the cached manifest.

---

## CI / deploy workflow

The included `.github/workflows/deploy.yml` runs on a **self-hosted GitHub Actions runner** living on your Docker host. The workflow:

1. Checks out this repo into the runner's workspace.
2. Resolves which `RELEASE_TAG` to deploy (workflow input → server `.env` → `latest`).
3. Verifies `.env` exists on the host (fails fast if missing — first-deploy guardrail).
4. `rsync`s the checkout into `DEPLOY_DIR`, preserving `.env` + bind-mount data dirs.
5. `docker compose pull` → `docker compose up -d` → wait for `/__health` to return 200.
6. `box migrate up` (idempotent — only runs unapplied migrations).
7. Clears CBWIRE's compiled-template cache + hits `?fwreinit=$APP_KEY`.

### Two placeholders you MUST replace

Open `.github/workflows/deploy.yml` and replace:

```yaml
runs-on: [self-hosted, your-deploy-host-docker]   # ← your runner's label
DEPLOY_DIR: /CONTAINERS/your-site                  # ← where this site lives on the host
```

`your-deploy-host-docker` is the label you assigned when registering the runner in this repo's **Settings → Actions → Runners → New self-hosted runner**. Use a descriptive label so a second host can register under its own label without this workflow firing on the wrong box.

### Self-hosted runner setup (one-time)

1. **Install the runner** on your Docker host: GitHub repo → Settings → Actions → Runners → New self-hosted runner. Follow the OS-specific install commands.
2. **Add a label** during install (e.g. `your-deploy-host-docker`) and copy that label into the workflow.
3. **Make the runner's user a member of the `docker` group** (or run as root): `sudo usermod -aG docker $USER && newgrp docker`.
4. **Install rsync** if it's not already there: `sudo apt install rsync` (Debian/Ubuntu) or `sudo yum install rsync` (RHEL/CentOS).
5. **Pre-create the deploy dir** with the right ownership: `sudo mkdir -p /CONTAINERS/your-site && sudo chown -R $USER /CONTAINERS/your-site`.
6. **Drop your `.env`** at `/CONTAINERS/your-site/.env` (copy from `.env.example`, fill in real values). The workflow will not run without it.
7. **Trigger the first deploy** — push to `main` or fire `workflow_dispatch`.

### Deploying without a self-hosted runner

If you'd rather not manage a self-hosted runner, you have two options.

**A. Manual deploy from the host (no GitHub workflow at all).** SSH into your Docker host and:

```bash
cd /CONTAINERS/your-site
git pull                                            # pull this repo's latest config
docker compose pull                                 # pull the product image
docker compose up -d                                # restart with new config / image
docker compose exec app box migrate up              # run any new migrations
docker compose exec app rm -rf /app/modules/cbwire/views/tmp/   # clear wire cache
docker compose exec app sh -c \
  'curl -sS "http://0.0.0.0:8080?fwreinit=$APP_KEY" -o /dev/null -w "fwreinit %{http_code}\n"'
```

This is also the **first-deploy procedure** before any CI is wired up — handy for verifying the stack works on the host before automating.

**B. SSH from a GitHub-hosted runner.** Replace the workflow's `runs-on:` with `ubuntu-latest` and add an SSH step. You'll need:

- A GHA secret `DEPLOY_SSH_KEY` with a private key the host accepts.
- A GHA secret `DEPLOY_HOST` (e.g. `user@your-host.example.com`).

A workable pattern using [`appleboy/ssh-action`](https://github.com/appleboy/ssh-action):

```yaml
runs-on: ubuntu-latest
steps:
  - uses: actions/checkout@v4
  - uses: appleboy/scp-action@v0.1.7
    with:
      host:     ${{ secrets.DEPLOY_HOST }}
      key:      ${{ secrets.DEPLOY_SSH_KEY }}
      source:   "docker-compose.yml"
      target:   "/CONTAINERS/your-site/"
  - uses: appleboy/ssh-action@v1.0.3
    with:
      host:     ${{ secrets.DEPLOY_HOST }}
      key:      ${{ secrets.DEPLOY_SSH_KEY }}
      script: |
        cd /CONTAINERS/your-site
        docker compose pull
        docker compose up -d
        sleep 5
        docker compose exec -T app box migrate up
        docker compose exec -T app rm -rf /app/modules/cbwire/views/tmp/
        docker compose exec -T app sh -c \
          'curl -sS "http://0.0.0.0:8080?fwreinit=$APP_KEY" -o /dev/null'
```

The self-hosted-runner workflow in this repo is more thorough (health-wait loop, `.env` presence guard, summary block) — copy from it as you build the SSH variant.

### Updating to a new product version

Two paths, same outcome:

- **Via the workflow.** GitHub → Actions → Deploy → Run workflow. Type the new tag (e.g. `v0.1.1`) into `release_tag`. The stack updates in place. The workflow does not write the tag back to your `.env`, so edit `.env` on the host too if you want the value to persist across un-tagged deploys.
- **Via `.env`.** SSH to the host, bump `RELEASE_TAG` in `/CONTAINERS/your-site/.env`, push any commit to this repo (or fire `workflow_dispatch` with a blank `release_tag`). The workflow picks up the server-side value.

### Rollback

If a deploy's health check fails, the stack is left at the broken tag — nothing auto-reverts. To recover: fire `workflow_dispatch` with `release_tag` set to the last-known-good tag. The workflow re-pulls + re-`up -d`s; the stack snaps back. File an issue on the [product repo](https://github.com/oistechnologies/bx-Blogger/issues) with the broken tag + logs.

---

## Reverse proxy

`docker-compose.yml` defaults to **not publishing any host ports** — it expects an [Nginx Proxy Manager](https://nginxproxymanager.com/) instance running on the same Docker host, reachable over a shared network named via `PROXY_NETWORK`. Find your NPM network with:

```bash
docker network ls | grep -i nginx
```

Then add a proxy host in the NPM UI:

- Forward hostname: `${COMPOSE_PROJECT_NAME}-app` (e.g. `your-site-app`)
- Forward port: `8080`
- Scheme: `http` (NPM terminates TLS in front)
- Enable SSL → request a Let's Encrypt cert → enable "Force SSL"

Per-field setup walkthrough: [NGINX-PROXY-MANAGER.md](https://github.com/oistechnologies/bx-Blogger/blob/main/docs/operators/NGINX-PROXY-MANAGER.md).

### Not using NPM?

Two paths in `docker-compose.yml`:

- **Caddy / Traefik / nginx running on the same Docker host:** keep the `proxy:` external network block, set `PROXY_NETWORK` to whatever your proxy publishes, and configure that proxy to forward to `${COMPOSE_PROJECT_NAME}-app:8080`.
- **No proxy at all (dev / single-host with TLS terminated elsewhere):** uncomment the `ports:` block under `app:` (`"${APP_HTTP_PORT:-8080}:8080"`), remove the `proxy:` external network block at the bottom of the file, and remove `- proxy` from the `app` service's `networks:` list.

---

## Troubleshooting

### Stack won't come up

```bash
docker compose ps                # check container state
docker compose logs app --tail=100
docker compose logs mysql --tail=50
```

Common first-deploy failures:

- **`.env` missing or DB password blank** — fill in the required values; restart with `docker compose up -d`.
- **MySQL volume already initialized with different credentials** — wipe with `docker compose down -v` (DESTROYS DATA) and bring up fresh, or change `.env` to match the existing volume.
- **NPM network doesn't exist** — `docker network ls | grep -i nginx`; set `PROXY_NETWORK` to the actual name.

### App is up but pages 500

```bash
docker compose exec app box migrate up                                  # often the cause
docker compose exec app rm -rf /app/modules/cbwire/views/tmp/           # stale wire cache
docker compose exec app sh -c 'curl -sS "http://0.0.0.0:8080?fwreinit=$APP_KEY" > /dev/null'
```

### Health endpoint check

```bash
docker compose exec app curl -sS http://0.0.0.0:8080/__health
docker compose exec app curl -sS http://0.0.0.0:8080/__health/full      # full ops rollup
```

### Logs are too noisy

`LOG_FORMAT=json` (default in this template) routes structured logs that play well with log shippers (Loki, Vector, etc.). Switch to `LOG_FORMAT=text` if you'd rather read them by eye in `docker compose logs`.

---

## Multiple sites on one host

Run as many bx-Blogger installs as you want on the same Docker host — each in its own deploy dir, each with its own unique `COMPOSE_PROJECT_NAME` (which namespaces every container, network, and volume). Per-host operator notes: [MULTI-INSTANCE.md](https://github.com/oistechnologies/bx-Blogger/blob/main/docs/operators/MULTI-INSTANCE.md).

---

## Links

- **Product repo:** [oistechnologies/bx-Blogger](https://github.com/oistechnologies/bx-Blogger)
- **Issues / feature requests:** [bx-Blogger/issues](https://github.com/oistechnologies/bx-Blogger/issues)
- **Operator docs (full set):** [bx-Blogger/docs/operators/](https://github.com/oistechnologies/bx-Blogger/tree/main/docs/operators)
  - [DEPLOY.md](https://github.com/oistechnologies/bx-Blogger/blob/main/DEPLOY.md) — single-site production deploy walkthrough
  - [NGINX-PROXY-MANAGER.md](https://github.com/oistechnologies/bx-Blogger/blob/main/docs/operators/NGINX-PROXY-MANAGER.md)
  - [MULTI-INSTANCE.md](https://github.com/oistechnologies/bx-Blogger/blob/main/docs/operators/MULTI-INSTANCE.md)
  - [BACKBLAZE-B2.md](https://github.com/oistechnologies/bx-Blogger/blob/main/docs/operators/BACKBLAZE-B2.md)
  - [S3-COMPATIBLE-PROVIDERS.md](https://github.com/oistechnologies/bx-Blogger/blob/main/docs/operators/S3-COMPATIBLE-PROVIDERS.md)
  - [S3-BACKUP-SETUP.md](https://github.com/oistechnologies/bx-Blogger/blob/main/docs/operators/S3-BACKUP-SETUP.md)
  - [MINIO-SELF-HOSTED.md](https://github.com/oistechnologies/bx-Blogger/blob/main/docs/operators/MINIO-SELF-HOSTED.md)
- **Container image:** [ghcr.io/oistechnologies/bx-blogger](https://github.com/oistechnologies/bx-Blogger/pkgs/container/bx-blogger)

---

## License

[MIT](LICENSE) — same as bx-Blogger itself.

> **bx-Blogger** → Write → Share → Inspire
