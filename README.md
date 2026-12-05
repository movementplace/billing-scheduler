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

It does nothing until **all three** are set (Settings → Secrets and variables → Actions):

| Name | Kind | Value |
|---|---|---|
| `RECONCILE_URL` | secret | the backend's `/billing/reconcile/run` address |
| `RECONCILE_KEY` | secret | the same value as `BILLING_RECONCILE_KEY` on the backend (Render) |
| `SCHEDULE_ENABLED` | variable | `true` |

Set `SCHEDULE_ENABLED` to anything else to stop it.

## Known limitations

- **60 days of inactivity:** GitHub disables scheduled workflows in a public repository after 60 days with no
  activity in the repository. It has to be re-enabled from the Actions tab (or kept alive with a commit).
- **Delays:** GitHub may start scheduled runs late, or occasionally skip one, when its runners are busy.

Neither is silent: the backend's billing health (`/billing/health`, watched by UptimeRobot on production) reports
`stalled` when no reconciliation pass has succeeded for 90 minutes, which sends an email. Webhooks, the athlete's return
page and the coach's "Check with Square now" keep working whatever happens to this timer; it only recovers missed events.
