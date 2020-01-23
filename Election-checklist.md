During a major election cycle:

## Slack Notifications
* Disable the Notice of Election scraper to reduce traffic in `#elections`.
* After the election, re-enable and run once with no `SLACK_WEBHOOK_URL` set to avoid flooding with ~3 months worth of backlog traffic, then set `SLACK_WEBHOOK_URL` (TODO: devise a better process for this)

## Boundary Export
* Disable scheduled run of `manage.py export_boundaries` (may cause out-of-memory errors during major elections)
* After the election, re-enable and re-build for the missed period on an instance with plenty of memory
