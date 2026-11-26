# X posts refresh (scheduled Worker)

The Community Notes timeline shows posts from X that can get a note. The route
`/api/x/eligible-posts` (`../frontend/functions/api/x/eligible-posts.ts`) keeps
one snapshot of them in KV and asks X for new posts when the snapshot is
about 4 hours old. Cloudflare Pages Functions have no schedule, so without
visitors the route never asks. This Worker sends one request to the route
each 4 hours, from 00:00 UTC. The route asks for 100 posts each time
(`X_ELIGIBLE_MAX` in the site's `wrangler.toml`). About 45 of them are new, and
the subject filter leaves out about half of the posts, so a call adds about 20.

The Worker sends no key and the route needs none from it: the route makes the
call to X only when the snapshot is old, so extra requests cost nothing.

## Deploy

Deploy it only with the owner's approval. It is a new Worker in the
Cloudflare account of the site:

```bash
cd demo/frontend && pnpm exec wrangler deploy --config ../x-refresh-worker/wrangler.toml
```

It is not deployed. The owner chose on 2026-11-26 not to deploy it in the
Cloudflare account `seamsadmin`, to keep the X cost low: without it, the route
asks X only when a visitor finds a snapshot older than 4 hours. It has no
`workers.dev` URL (`workers_dev = false`): it has no fetch handler, so that URL
would only answer 500. A local run of the handler (`wrangler dev --test-scheduled`,
then `/__scheduled`) logged `x-refresh: 200, 8 posts kept, stale false`.

`SITE_URL` in `wrangler.toml` names the site. Check a run with
`pnpm exec wrangler tail seams-voice-intents-x-refresh` (one log line a run:
the status, the number of kept posts and whether the answer was stale).
