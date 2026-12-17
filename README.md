# Karakuri Community

Shared flows for Karakuri (formerly Oni Automate), the Android automation app — your phone, on strings. Source: https://github.com/OniRyuk/oni-automate.

## Rules — non-harmful only
- **Safe actions only:** notification, toast, open app, open website, vibrate, flashlight.
- **No shell, Termux, HTTP, or run-flow steps.** The app blocks them on upload and on import (HTTP to arbitrary URLs is a tracking/exfil risk).
- No dangerous text patterns (the app scans for things like `rm -rf`, `curl|sh`, `su`, `chmod`, `pm uninstall`, `settings put`).
- URLs must be plain and honest — the full URL is shown before anyone installs.
- One JSON file per flow in `flows/`, named like `low-battery-alert.json`.

## How submission / moderation works
Tap **Share to community** in the app — it opens GitHub with your flow
prefilled as a new file. Submissions come in as pull requests / commits and
are **reviewed before merging**. That review is the moderation gate: nothing
reaches the in-app Community list until it's merged here.
Imported flows always start **disabled** in the app, so each person reviews
before enabling.
