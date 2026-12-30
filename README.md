# claude-quota

A local quota dashboard for parallel Claude Code sessions. One daemon, two clients (a CLI and a web view).

It exists to answer a single question:

> **Do I have enough headroom left in this 5-hour window to start the thing I'm about to start, and which session is eating it?**

> [!NOTE]
> **Status: implemented, pre-1.0.** The daemon, both OTLP receivers, the statusline ingest, calibration, projection, the CLI, and the web UI are all built and tested. What it still needs is a stretch of real-world use: the calibration and projection depend on assumptions about the two live streams that only real windows will fully confirm. Treat it as usable-but-young.

## Why

Claude Code enforces a rolling 5-hour usage window and a 7-day window. `/usage` gives you a point-in-time number, but it cannot tell you where the window is heading, how fast you are burning it, or which of several concurrent sessions is responsible. When you run three or four sessions at once, "can I start this next big task" becomes a real question with no good answer.

claude-quota watches those windows over time. It reads the true utilization percentage straight from Claude Code, attributes consumption to individual sessions, projects when you will hit the cap, and compares that against the actual reset time.

## What it does

- **True quota, not a guess.** The 5-hour and 7-day percentages come from Claude Code's own status line payload, not from counting tokens and estimating a limit.
- **Per-session attribution.** OpenTelemetry metrics rank concurrent sessions by real cost impact, so you can see which one is draining the window.
- **Time-to-exhaustion projection.** A burn-rate regression projects the cap-hit time and compares it to the real reset, with a confidence range rather than a single misleading number.
- **History.** Closed windows are retained so daily and weekly patterns are visible.
- **Headless and remote-friendly.** Runs as one daemon on a home server, reachable over Tailscale, with a CLI that works cleanly over SSH.

## Design principles

- **Not a proxy.** It never sits between Claude Code and the API.
- **No cloud, no auth, no multi-user.** Single operator, LAN or Tailscale only.
- **It reports, it never enforces.** It will not block or kill a session.
- **The status line is the only source of quota truth.** Everything else (telemetry, transcripts) is attribution, and is calibrated against that truth rather than trusted on its own.

## Architecture

```
Claude Code sessions (N concurrent)
  |- OTel metrics/logs ---------> OTLP receiver (in-daemon, :4317 grpc + :4318 http)
  |- statusLine hook -----------> POST /ingest/statusline
                                       |
                    +------------------v------------------+
                    |   claude-quotad   (FastAPI, :7788)  |
                    |   ingest . calibrate . project      |
                    +------------------+------------------+
                                       |  SQLite (WAL)
                    +------------------+------------------+
                    |                                     |
          GET /api/* + /events (SSE)          claude-quota / ccq (CLI)
                    |                                     |
               web client                            Rich TUI
```

One process. The OTLP receiver is embedded in the daemon rather than run as a separate collector, so there is nothing else to keep alive.

### Three data sources, three distinct jobs

| Source | Job |
|---|---|
| **statusLine hook** | The only source of quota truth. A fire-and-forget wrapper posts each render's JSON to the daemon. It never blocks your terminal and exits cleanly even when the daemon is down. |
| **OpenTelemetry** | The only source of attribution. Per-session, per-model cost and token metrics rank who is consuming the window. |
| **Transcripts** | The record of where usage went. `claude-quota ship` runs on each machine (a launchd agent, once a minute), reads what was appended to Claude Code's transcripts, and posts one row per API request. It covers what OTel misses: SDK runs, ATLAS jobs, Cowork, and machines without telemetry. Parsing lives in one module, `transcripts.py`. |

## Stack

- Python 3.12, FastAPI + uvicorn, SQLite with WAL.
- CLI: Typer + Rich.
- Web: a single page served by the daemon, vanilla JS, live updates over SSE.
- Packaged as a [`uv`](https://github.com/astral-sh/uv) project.

## Install

```bash
git clone https://github.com/Sam-Stuhl/claude-quota.git
cd claude-quota
uv sync
```

Then wire it into Claude Code and start the daemon:

```bash
uv run claude-quota install        # writes the statusline wrapper + patches ~/.claude/settings.json (idempotent)
uv run claude-quota daemon start   # start the background daemon
uv run claude-quota doctor         # verify all three integrations are arriving
```

`install` is idempotent and backs up `settings.json` before touching it; if you already have a status line configured, the wrapper chains to it so your line still renders. Restart existing Claude Code sessions afterward so they pick up the telemetry env. Then open the web view at `http://localhost:7788/`, or just run `uv run claude-quota now`.

## Usage

```
claude-quota                    # live TUI, full-screen Rich, ~1s refresh
claude-quota now                # one-shot ~6-line summary, for SSH and scripts
claude-quota sessions           # session leaderboard, sorted by share
claude-quota history [--days N] # per-window peaks and cap hits
claude-quota cost [--by model|agent|mcp|skill] [--window 5h|7d|today]
claude-quota usage [PATH...] [--window 7d] [--by model|mcp|skill|subagent|device|effort]
claude-quota ship [--since-days N] [--dry-run] [--no-labels]
claude-quota budget [key=value ...]   # today's share of the week, what is left; change the plan
claude-quota watch --alert 85   # exit 0 when a threshold is crossed
claude-quota install            # write the statusline wrapper + patch settings.json
claude-quota backfill [--days N] # same as ship --since-days N
claude-quota doctor             # verify the shipper, telemetry, statusline, and rate_limits
claude-quota daemon [start|stop|status|logs]
```

`ccq` is installed as a shorthand for the same entry point. Every subcommand supports `--json`, respects `NO_COLOR`, and drops to plain output when it detects a non-TTY so it pipes cleanly.

`claude-quota now` is the command that gets read most:

```
5h  ############+.......  62%   cutoff 3:58 PM . resets 4:41 PM . 43m SHORT
7d  ######+.............  31%   on pace
    atlas 34% . banking-dash 21% . planner 5% . bsi-intake 2% . other 0%
```

## At a glance and where it went

The page opens on three cards (5-hour window, week, projection) and a ranked
"Where it went" list for the 5-hour window, 24 hours, the week (since its reset)
or 30 days, cut by kind of work, project, model, session or host (`/api/overview`).
Kinds come from ATLAS's own filing of each session (its folder and repo) plus the
working directory: school, ATLAS development, roles, background routines, the
assistant, interactive terminals, other projects. Anything `classify` cannot place
is listed as unclassified with its biggest folders, never dropped. The old drill-down
below it is the "Explore" panel.

**Limits feeds.** The percentages come from whichever feed reported last: the
status line, the quota-meter mod (read by `ship` from its store file and posted to
`/ingest/limits`, because Claude Code does not run the status line command while a
mod owns the status line), or atlas-deck. A projection is only ever fitted from one
source and one window. A reading dies with its window: once the reset time has
passed, the dashboard says so instead of serving the old number.

## Weekly budget

The 7-day limit split across the days of the week, so a heavy Monday cannot
quietly spend Thursday. The week is the account's own window (it resets at a
fixed time, Wednesday 01:00 for Sam's). The first day runs from that reset to
midnight, the next six run midnight to midnight, and the last ends at the next
reset. Each day has a type, and each type a weight:

| Type | Default weight | Which days |
|---|---|---|
| Work day | 1.55 | Lumasoft shift days, from Cedar when `CEDAR_API_KEY` is set (else Mon and Thu) |
| School day | 1.0 | other weekdays |
| Light day | 0.45 | Saturday and Sunday |

The weights are measured, not guessed: from Sep 28 to Nov 10 (both machines
shipping) a work day averaged $182 of list-price use, a school day $118 and a
weekend day $53. A 10% reserve is never planned.

**A schedule plan replaces the three types, date by date.** ATLAS reads Sam's
real schedule from Cedar and his usage history and sets `schedule`, a map of
date to `{type, weight, label}`, replaced whole on each write (atlas,
`docs/specs/ATLAS Schedule Change.md`). A date it covers uses that weight; a
date Sam overrode by hand keeps his type; any other date falls back to the
types above. `{"schedule": {}}` clears it.

**Today's limit is dynamic.** It is what is left of the planned 90% (minus
everything used before today) split over today and the days still to come by
weight, so a day not fully used raises the allowance for the rest of the week
and an overspent day lowers it. It is fixed for the day: today's spend moves
tomorrow's number, not today's. Two bounds keep it sane: a **floor** (40% of the
day's fixed plan share, never more than what is left, `daily_floor`) and a
**cap** (2x the fixed share, `daily_cap`) so one underspent stretch cannot let a
single day eat everything; the surplus flows to the days after it. The **last
day** has no cap: it gets all that is left of the plan. The week **resets** with
the 7-day window and starts again from the full 90%. "Ahead of plan" compares the
week's use with the fixed plan through the end of today. The ATLAS hub guard, the
dashboard, the usage popup and the insights projection all read this one number
(`today.budget_pct`).

How the measured weekly percentage splits across days comes from shipped cost
times the week's own percent per dollar (0.083 to 0.095 %/$ through the week of
Nov 4), so the days always add up to the measured total. With no live reading
yet this week, last week's ratio estimates it and the answer says so.

Background work (scheduled runs, role check-ins, ATLAS helpers, event-triggered
jobs, tasks agents started) gets 25% of each day's budget, about its 30-day
share. `background.level` is what ATLAS reads before starting one: `hold` when
the week is into the reserve, today's limit is spent, background used its
share, the 5-hour window is past 70%, or a Lumasoft shift is under way; `warn`
when today is 80% spent or the week is ahead. The daily limit holds background
routines, agents' new sessions and Start cards, and nothing else.

**The main ATLAS chat is never blocked by the daily limit.** `chat` in the same
answer is advice, not a gate: `available` is always true and `tier_cap` says how
cheap a model to run it on. Past the daily limit alone the cap is `sonnet`
(`daily_only: true`); the weekly reserve or the 5-hour guard (70%) caps at
`sonnet`; the 5-hour hard guard (90%, `five_h_hard`) or a used-up week caps at
`haiku` (`level: throttle`). Otherwise `tier_cap` is null.

- Dashboard: the "Weekly budget" panel (today's left, the seven days, Adjust plan).
- `claude-quota budget` prints it; `claude-quota budget work=1.6 sat=light 2026-11-27=light reserve=15 bg=20 guard=60 cedar=off` changes the plan (`=auto` clears a day).
- `GET /api/budget` and `PUT /api/budget/plan` for the dashboard; `GET /ingest/budget`
  and `PUT /ingest/budget/plan` are the same behind the ingest token, for ATLAS and a
  CLI on another machine (a proxy's login lets `/ingest/*` through).

## Usage for ATLAS (`/ingest/insights`)

ATLAS's Usage page (in the ATLAS app, where Sam actually looks) is drawn from
`GET /ingest/insights?days=28`, behind the ingest token because session labels
are prompt text. Everything is in points of the weekly limit, not dollars:
each request's cost times its own week's percent per dollar (that week's
measured peak over its shipped cost, else the newest known ratio), so this
week's days add up to the measured weekly percentage. Days start at the reset's
clock time, like the budget's. It serves today hour by hour by kind of work
(with the running total, the last hour's burn and when today's budget runs out
at that pace), each of the last N days by kind with background split out, each
week's total, and today, this week and 30 days ranked by kind, project, model
and session (with ATLAS's session number and id, for links).

## Where it went (drill-down)

The "Where it went" panel (and `claude-quota usage`) answers which kind of use is
spending the quota, then lets you narrow it down. Every API request is placed at
category / group / session, and below a session come its turns (labelled with the
first 80 characters of what started them) and each turn's requests. Every level
shows list-price cost, share, estimated quota points, request and token counts,
and the change from the previous window of the same length. Any level can be
broken down by model, MCP server, skill, subagent, device or effort instead.

| Category | Group | How it is recognised |
|---|---|---|
| ATLAS chat | day | assistant-thread turns stamped `via web`, `telegram` or `deck` |
| ATLAS voice | day | turns stamped `via voice` |
| Scheduled runs | routine | turns stamped `via schedule` (the routine is their first sentence), sessions ATLAS started for a routine |
| Tasks you started | ATLAS folder | ATLAS sessions with `started_by = sam` |
| Tasks agents started | ATLAS folder | ATLAS sessions started by the coordinator, the assistant or a tool |
| Event-triggered | trigger | health-alert sessions and dispatched jobs |
| Role threads | role | sessions in `~/agents/<role>` or `~/atlas/roles/<role>`, and other non-interactive sessions carrying ATLAS turn stamps (`~/gym`, `~/money`, the school study and advisor folders) |
| Background helpers | helper | the fixed opening prompt of the memory gardener, portrait, job reviewer and quota probe |
| Terminal sessions | repo | ATLAS's `outside` sessions, and any interactive `claude` |
| Cowork | | transcripts under the Claude app's `local-agent-mode-sessions` |
| Uncategorized | folder | anything else, shown, never hidden |

ATLAS's own records come from `~/atlas/atlas.db`, read-only, on the machine that
hosts it. A row tagged `est` was placed by a heuristic rather than a record.

Turn and session labels are the first 80 characters of a prompt, and `/api/usage`
serves them like the rest of `/api/*`: without the ingest token. Put the dashboard
behind your proxy's access control (as the remote section below says), or ship with
`--no-labels`. `backfill` is now `ship --since-days N`: it fills this view, not the
OTel-based session panels above it, which start from live telemetry.

**What cannot be measured.** claude.ai chat, voice and the mobile app keep no local
record and expose no per-conversation usage, so they appear only as one grey line:
the quota the status line measured minus what every shipped request explains. That
needs status line samples in the window (some Claude Code session open) and trusted
calibration, and it also absorbs any machine that is not shipping. Costs are list
price (`pricing.py`); the subscription's real per-token weights are not published,
so quota points come from calibration and are estimates.

## Remote / multi-device (optional)

By default everything runs on `localhost`, on one machine. If you want a single
dashboard spanning several machines, run the daemon centrally and point each
device's Claude Code at it. This is an option, not the default.

**On the server** (e.g. a container via your own PaaS): set a shared secret and
persist the database.

```bash
docker build -t claude-quota .
docker run -d -e CLAUDE_QUOTA_TOKEN=<secret> -v claude-quota-data:/data \
  -p 7788:7788 claude-quota
```

Behind a reverse proxy the daemon serves everything on one origin (port 7788):
the API, the web dashboard, `/ingest/statusline`, `/ingest/limits`, `/ingest/usage`, and OTLP at
`/v1/metrics` + `/v1/logs`. Point it at `https://claude-quota.example.com`. The
token protects the machine ingest endpoints (`/ingest/*` and `/v1/*`); protect the
human-facing dashboard (`/`, `/api/*`, `/events`) with your proxy's own access
control.

**Storage.** By default the daemon writes SQLite to `/data` (mount a volume).
If your host has no persistent volume, set `DATABASE_URL` to a Postgres instance
instead and it stores everything there (build the image with the `postgres`
extra, which the bundled `Dockerfile` already does). The console deployment
(`console.toml`) uses SQLite on a `storage = "nas"` volume at `/data`; it ran on
Neon Postgres until that project hit its quota on 2026-11-05.

**On each device** that runs Claude Code:

```bash
uv run claude-quota install --server https://claude-quota.example.com \
  --token <secret> --device <name>
```

Add `--ship` to also load the launchd agent that ships transcripts, and pass the
secret with `--token-file /dev/stdin` to keep it out of shell history. Where
another tool manages `settings.json` (and already points `statusLine` at
`~/.claude/claude-quota-statusline.sh`), add `--no-settings`:

```bash
printf '%s' "$CLAUDE_QUOTA_TOKEN" | uv run claude-quota install \
  --server https://claude-quota.example.com --token-file /dev/stdin \
  --device <name> --no-settings --ship
```

The launchd agent runs the same `claude-quota` that ran `install`. On macOS a
launchd job cannot read `~/Desktop` (privacy rules), so if the checkout lives
there, run `uv tool install ~/Desktop/.../claude-quota` and install with
`~/.local/bin/claude-quota install ...` so the agent points outside it.

Clients don't run a local daemon: the wrapper posts the status line to the
server, the shipper posts transcript usage to `/ingest/usage`, and telemetry
(if configured) exports there over OTLP/HTTP. Each device is tagged so the
dashboard can separate them. A nice side effect: with all your machines
reporting, more of your account-wide usage becomes locally attributed, so the
grey `unattributed` slice shrinks.

## Status by area

All six milestones from the [spec](SPEC.md) are implemented:

- [x] **Ingest.** Daemon, SQLite, status line wrapper, `install`, `doctor`. Both streams land.
- [x] **Truth.** `/api/summary` and `claude-quota now` showing real 5h/7d from the status line.
- [x] **Attribution.** OTLP receiver (gRPC + HTTP), usage buckets, session leaderboard, `claude-quota sessions`.
- [x] **Calibration and projection.** The non-negative least-squares fit, burn rate, cutoff verdict, confidence range.
- [x] **Web.** SSE, the time-axis rail, the full page.
- [x] **History.** Closed-window history, trends, `claude-quota watch`.
- [x] **Where it went.** The transcript shipper, ATLAS-aware categories, the drill-down panel and `claude-quota usage`.
- [x] **Weekly budget.** Per-day shares of the 7-day limit, rebalancing, background gate for ATLAS, `claude-quota budget`.

What remains is validation against real windows over time, and the visual polish pass once a canonical design reference exists.

## Contributing

Issues and pull requests are welcome. The full design lives in [`SPEC.md`](SPEC.md); read it before proposing changes to the ingest, calibration, or projection logic, since those pieces depend on assumptions that are documented there.

## License

[MIT](LICENSE)
