# render-watch

Daily check of the PRJ3 group 05 backend on Render. The run list under the Actions tab shows when it ran and what it
found; the summary of each run shows the `/ping` result and the days left until the database expires.

A run fails, and GitHub sends a mail, when:

- `https://prj3-group05-backend.onrender.com/ping` does not answer with HTTP 200 (three attempts, 20 s apart).
- the free database expires within 7 days, or has expired. This repeats every day until `DB_EXPIRES` is changed.

Mails for scheduled runs go to the user who last edited the cron line in `.github/workflows/watch.yml`.

## After renewing the database

Set `DB_EXPIRES` in `.github/workflows/watch.yml` to the new expiry date (creation date plus 30 days) and push.

## Run it by hand

Actions tab, "Render watch", "Run workflow".
