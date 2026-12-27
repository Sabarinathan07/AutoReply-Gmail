# Deploying AutoReply-Gmail

**Status: planned, not deployed.** The current code is a local script. Finish the
changes in step 1 before you run it unattended on a real inbox.

The plan is a scheduled [Cloudflare Worker](https://developers.cloudflare.com/workers/configuration/cron-triggers/)
that checks Gmail every few minutes. It needs no server, and there is no web page to host.

## 1. Change the code first

Problems in the current version:

| Problem | Where | Fix |
|---|---|---|
| Handled emails are recognised by a hardcoded label ID (`Label_2`), which can differ between accounts | `isEmailThreadAnswered` in `utils/emailUtils.js` | Look up the ID of the `AutoReply` label by name |
| Replies aren't attached to the original thread, so the same email can be answered again | `sendAutoReply` | Send `threadId`, `In-Reply-To` and `References` |
| If the "already answered?" check fails, a reply is sent anyway | `isEmailThreadAnswered` | Skip the email when the check fails |
| An email is labelled as handled even if sending failed | `sendAutoReply`, `controller.js` | Pass the error on, and label only after a successful send |
| Newsletters, OTP emails, `no-reply` addresses and old mail all get a reply | `listEmails` | Filter them out (below) |

Rules for sending:

- Only reply to mail that arrived after the app was switched on.
- Skip mail with a `List-Unsubscribe` or `List-Id` header, an `Auto-Submitted` value
  other than `no`, or `Precedence: bulk`, `list` or `junk`.
- Skip `no-reply` style senders and your own address.
- Reply once per thread, at most once per sender every few days, with a daily limit.
- Add `Auto-Submitted: auto-replied` to every reply, so other auto-responders ignore it.
- Add a `DRY_RUN` setting that is on by default and only logs what would be sent.

Changes needed to run on Workers:

- Replace the `setInterval` loop in `index.js` with a `scheduled()` handler.
- Call the Gmail REST API with `fetch` instead of using `googleapis`.
- Read credentials from Worker secrets, because there are no local files to read.
- Keep the start time, sender history and daily count in Workers KV.

## 2. Set up Google

Try it with a spare Gmail account first. The app can read and send mail from the account.

1. Create or choose a project in [Google Cloud Console](https://console.cloud.google.com/)
   and enable the **Gmail API**.
2. Set up the OAuth consent screen. While its status is **Testing**, add your account as
   a test user. Refresh tokens expire after 7 days in this mode, so switch to
   **In production** before relying on the app. An "unverified app" warning is expected
   for a personal project.
3. Create an OAuth client of type **Desktop app** and save the download as
   `auth/credentials.json`.
4. In `auth/auth.js`, reduce `SCOPES` to `https://www.googleapis.com/auth/gmail.modify`.
   It covers reading, sending and labelling.
5. Sign in once on your computer to create `auth/token.json`, which holds the refresh token:

   ```bash
   npm install
   node -e "require('./auth/auth').authorize().then(() => console.log('Signed in'))"
   ```

   Don't use `node index.js` for this. It starts sending replies straight away.

`auth/credentials.json` and `auth/token.json` are in `.gitignore`. Never commit them.

## 3. Configure Cloudflare

```bash
npx wrangler login
npx wrangler kv namespace create STATE
```

Create `wrangler.toml`, using the namespace ID printed by the last command:

```toml
name = "autoreply-gmail"
main = "src/worker.js"            # created in step 1
compatibility_date = "2026-12-01"

[triggers]
crons = ["*/5 * * * *"]           # every 5 minutes

[vars]
DRY_RUN = "true"

[[kv_namespaces]]
binding = "STATE"
id = "YOUR_KV_NAMESPACE_ID"
```

Add the secrets. Each command asks for the value, so it stays out of your shell history:

```bash
npx wrangler secret put GOOGLE_CLIENT_ID
npx wrangler secret put GOOGLE_CLIENT_SECRET
npx wrangler secret put GOOGLE_REFRESH_TOKEN
```

## 4. Deploy in dry-run mode

```bash
npx wrangler deploy
npx wrangler tail
```

Watch the logs for a few days. Check that only real people are listed and that no thread
appears twice.

## 5. Start sending

1. Set `DRY_RUN = "false"` in `wrangler.toml` and run `npx wrangler deploy`.
2. Email the account from another address. You should get one reply, in the same thread.
3. Wait for two more runs and confirm that no second reply arrives.

## Stopping it

- **Pause sending:** set `DRY_RUN = "true"` and deploy again.
- **Remove it:** run `npx wrangler delete`.
- **Cut off Gmail access:** remove the app at <https://myaccount.google.com/connections>.

If a secret leaks, delete the OAuth client in Google Cloud Console and create a new one.
Removing the file from git is not enough.
