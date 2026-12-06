# billing-scheduler

A timer, nothing else. Every 30 minutes a GitHub Actions workflow asks the Performance Charting backend to run one
billing reconciliation pass (catching any Square notification that was missed). Everything the pass does happens in the
backend; this repository holds no application code, no client information and no credentials.

## Why a separate public repository

Scheduled runs in a private repository count against the account's 2,000 free Actions minutes a month; a run every 30
minutes would use about 1,440 of them. Standard GitHub-hosted runners are free for public repositories.

## How it is protected

- The backend address and its key live only in this repository's encrypted **Actions secrets** (`RECONCILE_URL`,
  `RECONCILE_KEY`). They are never printed: the log shows only the HTTP status code.
- The workflow has no repository permissions (`permissions: {}`) and uses no third-party actions.
- Pull requests from forks never receive secrets.
- The address it calls can only start a reconciliation pass, which reads from Square and is safe to run any number
  of times. It can never create a charge, a checkout or a subscription.

## Turning it on and off

It runs only when **all three** are set (Settings → Secrets and variables → Actions):

| Name | Kind | Value |
|---|---|---|
| `RECONCILE_URL` | secret | the backend's `/billing/reconcile/run` address |
| `RECONCILE_KEY` | secret | the same value as `BILLING_RECONCILE_KEY` on the backend (Render) |
| `SCHEDULE_ENABLED` | variable | `true` |

Set `SCHEDULE_ENABLED` to anything else to stop it: the run is then skipped (grey), which is the deliberate "off".

If `SCHEDULE_ENABLED` is `true` and either secret is missing, the run **fails** (red, and GitHub emails the owner),
naming the missing secret. A setup that can't work never looks green.

**Testing without the schedule:** Actions → reconcile → Run workflow runs one pass even while `SCHEDULE_ENABLED` is
off. Tick *failure_alert_test* to send a deliberately wrong key: that run fails on purpose, so the failure email can be
checked. The backend answers 200 for a good pass, 403 for a wrong key, and 502 for a pass that hit errors (the run fails
and GitHub emails the repository owner). A second run while one is going waits for it (`concurrency`), and the backend
also refuses to run two passes at once.

## Known limitations

- **60 days of inactivity:** GitHub disables scheduled workflows in a public repository after 60 days with no
  activity in the repository. It has to be re-enabled from the Actions tab (or kept alive with a commit).
- **Delays:** GitHub may start scheduled runs late, or occasionally skip one, when its runners are busy.

Neither is silent: the backend's billing health (`/billing/health`) reports `stalled` when no reconciliation pass has
succeeded for 90 minutes. A keyword monitor on that address (UptimeRobot: alert when the page does not contain
`"status":"ok"`) turns that into an email. Webhooks, the athlete's return
page and the coach's "Check with Square now" keep working whatever happens to this timer; it only recovers missed events.
