---
name: stadium-stopwatch-setup
description: Set up and verify the stadium-stopwatch development environment. Use when onboarding its checkout, starting the static app, or running a scheduled readiness check.
---

# Stadium Stopwatch setup

## Prepare the checkout

Use the existing `stadium-stopwatch` checkout. Each Codex Cloud task already runs in an isolated environment. Create a Git worktree only if the user requests one.

Run these steps from the checkout root. Respect any repository instructions and record the current Git revision for the report. The app is served directly from `index.html` using Python 3. It requires no dependency installation, build, backend, or credentials. Google Fonts are optional because the page specifies fallback fonts.

## Start and verify the server

Check that port 3000 is free. Reuse the server if it already serves this checkout. If another service owns the port, select a free port and use it in both commands. Start the server in a separate terminal session.

```sh
python3 -m http.server 3000 --bind 127.0.0.1
```

From the checkout root, confirm that the HTTP response matches the repository's HTML.

```sh
set -o pipefail
curl --noproxy '*' -fsS http://127.0.0.1:3000/ | cmp - index.html
```

## Verify stopwatch behavior

Use an available browser to load the same URL. Check the following in order.

1. The initial time is `00:00:00.00` and the event list is empty.
2. Starting the stopwatch advances time and enables event recording.
3. Recording two events adds two entries to the list.
4. Pausing holds the displayed time steady and disables event recording. Resuming advances time again.
5. Resetting restores the initial display and clears the event list.

If a browser is unavailable, complete the HTTP check and report the browser checks as unrun. If a check fails, investigate and report the failing step and its cause when known. Keep repository files unchanged during setup and verification. When running a scheduled check, stop any server you started after collecting results.

## Report the result

State the revision checked, the HTTP and browser results, and any blocker. Use evidence from this run for each result.
