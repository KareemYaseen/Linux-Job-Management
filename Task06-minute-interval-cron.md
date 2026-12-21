# Task 6: Configure Minute-Interval Recurring Tasks

## Objective
Configure a high-frequency recurring cron job that executes every minute and appends the current system timestamp to `/tmp/cron-test.txt`.

## Implementation

### 1. Ensure cron daemon is running

```bash
sudo systemctl enable --now crond
systemctl is-active crond
```

### 2. Configure the cron job

Opened the user's crontab:

```bash
crontab -e
```

Added the following schedule:

```bash
* * * * * /usr/bin/date >> /tmp/cron-test.txt 2>&1
```

### 3. Verify cron configuration

Command:

```bash
crontab -l
```

Output:

```text
* * * * * /usr/bin/date >> /tmp/cron-test.txt 2>&1
```

### 4. Verify execution

Command:

```bash
cat /tmp/cron-test.txt
```

Actual output:

```text
Mon Dec 21 09:06:01 PM EET 2026
Mon Dec 21 09:07:01 PM EET 2026
Mon Dec 21 09:08:01 PM EET 2026
Mon Dec 21 09:09:01 PM EET 2026
```

### 5. Count recorded executions

Command:

```bash
wc -l /tmp/cron-test.txt
```

Actual output:

```text
4 /tmp/cron-test.txt
```

## Result

Successfully configured a recurring cron job using the schedule `* * * * *`.

The job executed every minute and appended the current system timestamp to `/tmp/cron-test.txt`.

Four successful timestamp entries were recorded, confirming that the recurring task is working as expected.
