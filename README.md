# DAB housing alerts only

This standalone package is based on the recovered November 9 DAB watcher.
It checks DAB-Lejerbo listings and sends Telegram alerts (and optional Slack alerts).
It contains no Telegram listener, inbound command handling, application form automation,
or automatic housing submissions. It does not contain the unavailable Waitly watcher.

## Run locally

Use Node.js 22 or newer. From this folder:

```sh
npm ci
npx playwright install chromium
```

On Linux, if browser system dependencies are missing, use
`npx playwright install --with-deps chromium` instead.

Copy `.env.example` to `.env` and enter your Telegram bot token and chat ID.
Do not share or commit `.env`.

```sh
node --env-file=.env src/check-apartments.js
```

If your scheduler supplies environment variables, use `npm run check` instead.
Each invocation checks once and exits. Use Windows Task Scheduler or a server
scheduler for repeat checks, with this folder as its working directory and no
overlapping runs. This package has no always-running service.

The first successful run sends a snapshot of matching listings. Later runs alert
on new listing IDs. Keep `.state/seen-housing-ids.json` between runs so it remembers
which listings it already announced. Copy your existing `.state` folder into this
folder if you want to keep that history. Listings absent for the configured number
of successful checks are forgotten and may alert again if they reappear.

## Replacing the version with applications

Stop/cancel any running Telegram Application Listener job or local listener process
first: changing files does not stop an already running process.

Use this as a fresh folder. Extracting it over an old repository does NOT remove old
files. If updating an existing repository, explicitly delete:

- `.github/workflows/telegram-apply.yml`
- `src/telegram-apply.js`
- `src/dab-application.js`
- `src/application-command.js`
- `src/application-state.js`
- `test/application.test.js`
- `test/form-preparation.browser.js` (if present)
- `TELEGRAM_APPLICATIONS.md`

Replace `src/check-apartments.js` with this version. In an existing larger project,
remove `listen:applications` from package.json and any test command that references
removed tests. Keep its other scripts/dependencies if other watchers still need them;
this package's package.json is for the standalone DAB watcher only.

Keep `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`. The old applicant details,
authorized-user list, submission toggle, listener duration and GitHub application
state settings are no longer used. Replies such as `apply 1` will do nothing once
all old listener processes have stopped. Old Telegram messages are not edited.

There is no GitHub Actions workflow in this standalone package. Removing the
listener does not by itself reverse GitHub's restriction or establish approval
for running the remaining watcher on Actions.

## Validation and provenance

The existing listing extraction and notification state behavior is preserved;
only the application-command footer was removed from the watcher. Application-only
files, npm commands and the unused Twilio dependency are omitted. The lockfile is
newly generated for this standalone package; this is not a recovered complete
historical repository. Offline checks verified message output, syntax and package
entry points. No live listing scrape or real notification was sent during packaging.
