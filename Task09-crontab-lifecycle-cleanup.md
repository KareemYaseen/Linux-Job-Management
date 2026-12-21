# Task 9: Crontab Lifecycle Management & Cleanup

## Objective
Manage the current user's cron table and safely remove previously configured test jobs to prevent unnecessary background execution and log pollution.

## Implementation

### 1. Display the active crontab

Command:

```bash
crontab -l
```

Actual output before cleanup:

```text
* * * * * /usr/bin/date >> /tmp/cron-test.txt 2>&1
0 2 * * * echo "Daily maintenance task executed successfully" >> /tmp/daily-task.txt
```

### 2. Open the crontab editor

```bash
EDITOR=nano crontab -e
```

### 3. Remove test jobs

Removed the following test entries:

```bash
* * * * * /usr/bin/date >> /tmp/cron-test.txt 2>&1
0 2 * * * echo "Daily maintenance task executed successfully" >> /tmp/daily-task.txt
```

Saved the updated crontab without active test jobs.

### 4. Verify cleanup

Command:

```bash
crontab -l
```

Expected output:

```text
no crontab for karim
```

## Execution Evidence

### Before Cleanup

Both test jobs were registered in the current user's crontab.

### After Cleanup

The crontab should return `no crontab for karim`, confirming that no active user cron jobs remain.

## Result

The test jobs from Tasks 6 and 8 were identified and removed from the current user's crontab.

The cleanup prevents further scheduled executions and unnecessary updates to the test output files.
