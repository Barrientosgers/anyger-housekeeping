# Deploying for free (Render + Neon)

No credit card and nothing paid. Free tiers can change; check each provider's current limits.

## 1. Database (Neon)

1. Sign up at neon.tech with GitHub or email.
2. Create a project (region closest to California, e.g. US West).
3. Copy the **connection string** (it is one line starting with `postgres://` and containing your database user, password, and host). Treat it as a secret.

## 2. Web service (Render)

1. Sign up at render.com with GitHub.
2. **New > Blueprint**, pick this repo; Render reads `render.yaml`.
3. When asked, paste `DATABASE_URL` (the Neon string). `SESSION_SECRET` is generated for you. `SENTRY_DSN` is optional; leave blank.
4. Deploy. The app creates its tables on first start. The live URL looks like `https://your-app.onrender.com`.
5. Check `https://<your-url>/healthz` returns `{"ok":true}` (this one also checks the database; `/ping` checks only that the app is running).

## 3. Create the owners' login

From your laptop, without putting the secret in shell history:

```bash
read -rs DATABASE_URL && export DATABASE_URL     # paste the Neon string, press Enter
npm run user:create -w server -- owners@example.com admin
unset DATABASE_URL
```

You will be asked for the password twice (hidden). Use a long passphrase they can type, 12+ characters.

### One setting that matters for security

In the same Environment screen add `TRUST_CLOUDFLARE_IP` = `true`. Render puts Cloudflare in front of your app, and this tells the app to read each visitor's real address from Cloudflare so the rate limits (5 booking requests per hour, 10 login attempts per 15 minutes) apply to each visitor properly. Never set it on a host that is not behind Cloudflare. Then confirm with `scripts/security-probe.sh https://<your-url> --rate-limit`.

## 4. Share the booking link

Clients use `https://<your-url>/book`. Put it on a business card, text it to new clients, or save it as a shortcut on your phone. Requests show up as a yellow banner on the calendar. Nothing is emailed or texted yet (Phase 4 adds a text to the owner).

## 5. Keep it awake (optional, free)

Render's free service sleeps when idle, so the first open can take 30-60 seconds. Create a free monitor at uptimerobot.com (or cron-job.org) that requests `https://<your-url>/ping` every 10-14 minutes. **Use `/ping`, never `/healthz`**: `/healthz` queries the database, and polling it keeps Neon's free compute awake around the clock until its monthly compute allowance runs out, which crashes the app until the next billing period.

## 6. Backups

Neon free-tier backup retention is limited. Take a manual backup occasionally:

```bash
read -rs DATABASE_URL && export DATABASE_URL
pg_dump "$DATABASE_URL" > anyger-backup-$(date +%F).sql   # contains personal data: keep it private, never commit
unset DATABASE_URL
```

Files named `anyger-backup-*.sql` are git-ignored, but keep backups outside the repo anyway.

## Usage numbers (for your résumé, real only)

```sql
SELECT event, sum(count) FROM usage_counters GROUP BY event;
```
