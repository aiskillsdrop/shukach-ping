# shukach-ping

Keep-alive pinger for the Шукач beta on Render's free tier.

Every 10 minutes a GitHub Actions job runs `curl $SHUKACH_URL/ping`, so the service doesn't spin down after 15 idle minutes. The ping only gets a plain `pong` and doesn't touch the database.

The target is set by the repository variable `SHUKACH_URL`, for example `https://shukach.onrender.com`. The job is skipped while that variable is unset.

Note: GitHub may delay scheduled runs by a few minutes, and it disables schedules in public repos after 60 days without commits.
