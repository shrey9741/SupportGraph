# Hosting a public demo

A free, public demo on Render: the API as a Docker service and the UI as a static site, from `render.yaml`.
Expect two limits on free hosting: the API **sleeps after about 15 minutes idle** (the first request then takes up
to a minute), and its **database is wiped on every restart or deploy**. Accounts are recreated from environment
variables, tickets are not. Do not describe it as a production deployment.

Check Render's current pricing page for the free-tier limits before you rely on them; this guide was written from its docs, and I could not test a live deploy from here.

## Before you start
1. Push the repo to GitHub, including `render.yaml`.
2. Create the Groq key you want the demo to use. Use a **separate key** from your personal one, so you can revoke it.
   If your Groq account is on a paid plan, set a monthly spend limit in the Groq console. The app's own
   `DAILY_TICKET_CAP` (40 per UTC day) is a second guard, not the only one.
3. Pick two passwords (8+ characters, upper and lower case, a digit): one for the admin, one for the demo reviewer.

## Deploy
1. Render dashboard > **New** > **Blueprint** > pick the repo. Render reads `render.yaml` and proposes two services.
2. Fill the prompts for `supportgraph-api`: `GROQ_API_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `DEMO_REVIEWER_EMAIL`,
   `DEMO_REVIEWER_PASSWORD`. Render only asks for `sync: false` values when the Blueprint is first created, so for `CORS_ORIGINS` (and `VITE_API_URL` on the web service) type the placeholder `https://placeholder.example` now and correct them in the dashboard in steps 4 and 5. Apply. Wait for the API to go live.
3. Copy the API's URL (`https://supportgraph-api-xxxx.onrender.com`). Open `https://<that URL>/health`: it should
   return `{"status":"ok", ... "demo":true}`.
4. In the dashboard, open `supportgraph-web` > Environment and set `VITE_API_URL` to the API URL (no trailing slash), and `VITE_DEMO_EMAIL` /
   `VITE_DEMO_PASSWORD` to the **demo reviewer** values. Deploy it. These are baked in at build time, so changing
   them later needs a rebuild (Manual Deploy > Clear build cache & deploy).
5. Copy the web site's URL, set it as `CORS_ORIGINS` on the API (Environment tab), and let the API redeploy.
6. Open the web URL. You should see the login page with a **Try the demo as a reviewer** button.

## Check it works
- Click the demo button, run a sample ticket in the Live Console, and watch the trace stream.
- Sign out, then sign in as the admin and open **Reviewer accounts** to confirm admin-only pages work.
- Reload the page: you should stay signed in.
- Try to change the demo reviewer's password: it should be refused.

## Costs and abuse
- Every new ticket makes about four model calls. 40 tickets a day is roughly 160 calls. Lower `DAILY_TICKET_CAP`
  if you share the link widely. When the cap is reached the API returns 429 and the UI shows the message.
- The demo reviewer can submit tickets and review them, but cannot manage accounts or change passwords.
- To shut the demo down, suspend the API service in Render or revoke the demo Groq key.

## If something fails
- "Cannot reach the API": the API is asleep or `VITE_API_URL` is wrong. Wait a minute, then retry.
- Login works but every call fails with a CORS error in the browser console: `CORS_ORIGINS` does not exactly match the
  web URL (scheme and no trailing slash).
- API will not start: Render's log names the missing or weak variable (`JWT_SECRET`, `ADMIN_PASSWORD`,
  `DEMO_REVIEWER_PASSWORD`).
