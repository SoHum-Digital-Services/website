# Infrastructure status (website, hosting, identity, placeholders)            updated 2026-12-15 by Desk · Infrastructure

Scope: the marketing website `sohum.cc` (this repo), hosting across Google Cloud (`sohum-509918`), Cloudflare, Supabase (`sohum`), Render and Vercel, domains, SoHum ID (`sohum-id-web`), the Bhakti, Spiritual and Vachini placeholders, and, as hosting, the GeoZipTag domain and email set-up. Facts were read on 2026-12-13, read-only; nothing was changed. "Not verified" means exactly that. Previous refresh: 2026-10-27.

## Now

- Ledger refresh (this pull request). No build in flight.

## Next

1. Contact form: give `website` a Resend key as a Cloud Run secret once the owner supplies one (see Waiting on the owner). Also decide whether `/dashboard` stays (see Blocked).
2. Render clean-up: Render is running again (see Live), so the old rollback copies are live and auto-deploy from commits to the old `siddharthasharma9537/*` repositories. Retire them on the owner's word (Waiting on the owner 2).
3. Put a deploy note in this repo's `README.md` (still create-next-app text): Cloud Build trigger `website-main`, Dockerfile, `ENGINE_URL`, no env vars set today.
4. GeoZipTag hosting: keep the Workers free-plan request count in view (limit 100,000 requests a day for the whole Cloudflare account, which now also carries the SoHum Workers). Revisit the "host the app on Pages" option in the GeoZipTag runbook when its trigger is met.
5. Placeholders: decide whether the Bhakti, Spiritual and Vachini backends move off Render (front ends are on Cloud Run).
6. SoHum ID portal (`sohum-id-web`): not started; starts when the owner schedules ID-1.

## Blocked

- **Contact form still cannot send mail.** Cloud Run `website` is now on revision `website-00006-d8z` (was `-00004`) and **still has no environment variables**, so `RESEND_API_KEY` is unset. `POST /api/contact` with an empty body returns 400 as designed; I did not send a valid submission (it would email `info@sohum.cc`), so the 500 "not configured" path is inferred from the empty configuration, not observed. The `/dashboard` ops page needs its own variables (`DASHBOARD_PASSWORD`, `DASHBOARD_SESSION_SECRET`, tokens) and is equally unconfigured; whether it is still wanted is not known.

## Waiting on the owner

1. **Resend key for the contact form.** Create a Sending-access key for `send.sohum.cc` in Resend; a session stores it as a Cloud Run secret (or the owner sets it). Never in chat or a repository.
2. **Render: decide what to retire.** The billing suspension of 2026-10-24 is gone: all 10 services show "not suspended" (most updated about 2026-11-01), all on the free plan, so no monthly cost is visible in the API. Proposed retirement, after each owning desk confirms nothing calls it: `darshan-gateway`, `sohum-shop`, `vani-gateway`, `vani-alexa` (Cloud Run copies are live), `spjrsd-backend` (Cloud Run copy live since 2026-10-25), `sohum-bhakti`, `sohum-spiritual`, `sohum-vachini` (only if their backends move to Cloud Run), `peetham-auth-backend` (not part of the suite; owner to say). Keep `cheruvugattu-web` (serves `cheruvugattu.online`). If any is left running, its auto-deploy still follows the old repository.
3. **Paused `chanttracker` Supabase project** (`neqnfukluaxwgtjjgrfu`, still INACTIVE). Leave paused; delete only after Desk · ChantTracker confirms nothing is left behind. Check in the Supabase dashboard how long a restore stays possible.
4. **Supabase advisories** on the `sohum` project (SECURITY DEFINER functions callable by `anon`, leaked-password protection off). Review with the owner before any change. Not re-run today.
5. **Gemini credits** (master document section 10: Gemini answered 402 on 2026-10-17). Not re-tested today; the top-up is the owner's.
6. **Delete merged remote branches** in this repo: `privacy-page`, `sohum-account-section`, `sohum-mark` (PRs #3 to #5), and now also `status/ledger` and `fix/spjrsd-temple-name` (PRs #6, #7) if they still exist.
7. **Five old README fixes** (owner's personal GitHub account): `spjrs-devastanam`, `peetham-web`, `gativani-core`, `chanttracker`, `gativani-app`. Not re-checked today; say whether to fix them or archive the repositories.
8. **GeoZipTag: confirm two small items from its runbook.** (a) Cloudflare's analytics beacon is blocked by the site's own content-security-policy and logs a console error; turn Web Analytics off for the Pages project or allow the host in `site/_headers`. (b) DMARC is `p=none`; consider `p=quarantine` after a few weeks of clean reports. Neither is urgent.
9. **Unused Google Cloud project `sohum-geoziptag`** (under the `cheruvugattu.online` organisation). It is empty of use since the Play-verification project below replaced it; deleting it is the owner's call and has not been done. Reason for the replacement: the organisation policy `iam.managed.disableServiceAccountKeyCreation` blocks service-account keys there.

## Open pull requests

None open on `SoHum-Digital-Services/website` apart from the one carrying this refresh. Merged since the last ledger: #6 (the ledger), #7 (Cheruvugattu temple name, 2026-12-03). Placeholder repos and `sohum-id-web`: not re-surveyed today (last seen 2026-10-27: only `main`, nothing open).

## Live

| Thing | Where it runs | Checked 2026-12-13 |
|---|---|---|
| `sohum.cc`, `www.sohum.cc` | Cloudflare in front of Cloud Run `website` (asia-south1, revision `website-00006-d8z`), Next.js standalone; rewrites to the Cloud Run engine `panchangam`. Cloud Build trigger `website-main` deploys on push to `main`, so **merging deploys**. | HTTP 200 |
| Vercel | Paused since 2026-10-12 (not re-checked today). | |
| `darshan.sohum.cc` | Cloud Run behind Cloudflare | 200 |
| `gativani.sohum.cc` | Cloudflare Worker `gativani` (modified 2026-12-05) | 200 |
| `console.sohum.cloud`, `sohum.cloud` | Console on Cloudflare Worker `sohum-console` (modified 2026-12-12) with Cloud Run `sohum-console-web` (revision `-00009-nfx`) and `sohum-console-api`; apex redirects 301 to the console via Worker `sohum-cloud-apex-redirect`. Which of Worker or Cloud Run answers is not verified. | 307 to `/signin`; 301 |
| `cheruvugattu.online` | Render static site `cheruvugattu-web` | 200 |
| Cloud Run services in `sohum-509918` | 18 services: chanttracker-web, darshan-gateway, darshan-web, panchangam, purohit-api, purohit-web, sohum-bhakti-web, sohum-console-api, sohum-console-web, sohum-shop, sohum-shop-web, sohum-spiritual-web, sohum-vachini-web, spjrsd-backend, vani-alexa, vani-gateway, vani-web, website | listed |
| Cloudflare Workers (12) | geoziptag-app, sohum-veda-player, sohum-panchangam-app, purohit-proxy, sohum-cloud-apex-redirect, sohum-shop-domain, gativani-redirect, gativani, sohum-console, spjrsd-keepalive, sohum-edge, autumn-art-cf98 (a test worker from 2026-05-31; owner to say if it can go) | listed |
| Cloudflare R2 and KV | R2: chanttracker-audio, gativani-audio, sohum-veda-audio, spjrsd-gallery. KV: CATALOG_CACHE. Pages projects, DNS records and Email Routing are not readable with the tools this session has; see the GeoZipTag row. | listed |
| Render | All 10 services "not suspended" (suspension of 2026-10-24 cleared, about 2026-11-01). Free plans. Two of the four rollback copies did not answer on a plain request within 20 s (`darshan-gateway`, `vani-gateway`; may be cold starts); others answered 404 on `/health`. Whether any caller still uses them is not verified. | Render API, HTTP |
| Supabase | `sohum` (ap-northeast-2) ACTIVE_HEALTHY; `gativani` ACTIVE_HEALTHY (storage is Desk · GatiVani's); `chanttracker` INACTIVE (paused). | API |
| SoHum ID portal | Not built (not re-checked; no sign of change). | |
| Placeholders | Backends back on Render (see above), web front ends on Cloud Run with `*-main` Cloud Build triggers; no DNS for `bhakti.`, `spiritual.`, `vachini.`, `id.sohum.cc` (not re-checked). | |
| **GeoZipTag domain, website, app and email** (hosting only; the app itself is Desk · GeoZipTag's) | `geoziptag.com` registered at Spaceship (2026-12-12, auto-renew on) with its nameservers on Cloudflare (`mark.` and `veronica.ns.cloudflare.com`, zone on the free plan). `geoziptag.com` and `www`: Cloudflare Pages project `geoziptag-website`, Git-connected to the GeoZipTag repository (production branch `main`, output `site`). `geoziptag.sohum.cc`: same site, old address. `app.geoziptag.com`: Worker `geoziptag-app`, which proxies the GitHub Pages build; GitHub Pages must stay up and its custom-domain setting off, because the Android and iPhone apps hard-code the GitHub address. Email: Cloudflare Email Routing forwards `support@`, `privacy@`, `hello@` to the shared inbox, catch-all off, receive-only; DMARC `p=none`. Source of this row: GeoZipTag `docs/DOMAINS_AND_EMAIL.md` (main, 2026-12-13). | Confirmed myself: NS records, MX (three `route*.mx.cloudflare.net`), DMARC record, HTTP 200 on `geoziptag.com`, `www`, `app` and `geoziptag.sohum.cc`, and Worker `geoziptag-app` present (created 2026-12-12). **Not verified:** the Pages project, Git connection, Email Routing rules and destination, the Spaceship registration and auto-renew. |
| **GeoZipTag Play verification** (cloud pieces only; the function and its behaviour are Desk · GeoZipTag's) | Google Cloud project `sohum-geoziptag-play`, owned by the owner's personal Google account, **no organisation** (so the key policy above does not apply). Google Play Android Developer API enabled. Service account `geoziptag-play-verify` in that project: no IAM roles, one JSON key. The key is kept on the owner's Mac outside any repository and is also stored as the Supabase function secret `GEOZIPTAG_PLAY_SERVICE_ACCOUNT`; nothing else about it is recorded here. In Play Console the service account is invited for GeoZipTag only, with View financial data and Manage orders and subscriptions. Supabase function `geoziptag-actions` 0.2.0 and migration 0003 were deployed 2026-12-15 by Desk · GeoZipTag; its details are in GeoZipTag's `STATUS.md`. | Reported by HQ, who did the browser steps on the owner's instruction (2026-12-15). **Not verified by this desk:** the project, API, service account, key and Play Console invitation (no read access here), and the function version (GeoZipTag's `STATUS.md` states it). No cloud console was touched for this entry. |

Master-document rows to correct (a Contracts change, via HQ): section 4.4 says the Render rollback copies "run, unused" (true again now); section 10's Render rows (suspension of 2026-10-24) are stale; GeoZipTag's domain, Pages and email set-up and the extra Cloudflare Workers are not in section 3.4.
