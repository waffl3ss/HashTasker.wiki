# Analytics

**Admin > Analytics** (admins only) summarizes every job ever run on the server.

## Data Source

Each job is snapshotted into a permanent analytics table when it is created and updated as its status changes. Analytics survive manual deletion and the 45-day auto-purge.

## NTDS Filter

Jobs flagged as NTDS (mode 1000 with more than 300 hashes) are **excluded by default**, because a single domain dump would dominate every statistic. Use the toggle at the top of the page to include them. Every chart and table respects the filter.

## What Is Shown

**Summary cards**: total jobs, hashes submitted, hashes cracked, overall crack rate, average hashes per job, and completed/failed/cancelled counts. Cancellations after 20+ minutes of runtime are counted separately as meaningful cancellations.

**Runtime**: average, total, longest, and shortest job runtime, and a distribution chart from under 1 minute to over 24 hours.

**Charts**
- Jobs over time (daily, weekly, monthly, yearly)
- Job status breakdown
- Crack rate distribution per job
- Peak hours (job creation by hour, UTC)

**Tables**
- Top wordlists and rulesets by usage
- Wordlist effectiveness (crack rate per wordlist, completed jobs only)
- Success rate by hash mode
- Hash mode usage
- Top 10 largest jobs

## Clearing Analytics

Admins can wipe all analytics data from this page. It requires three confirmations and cannot be undone.
