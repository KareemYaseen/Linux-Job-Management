# Task 8: Configure Off-Peak Daily Schedules

## Objective
Configure a daily cron job to execute at 02:00 AM and append a maintenance status message to `/tmp/daily-task.txt`.

## Implementation

### 1. Configure the cron schedule

```bash
EDITOR=nano crontab -e
```

Added the following entries:

```bash
* * * * * /usr/bin/date >> /tmp/cron-test.txt 2>&1
0 2 * * * echo "Daily maintenance task executed successfully" >> /tmp/daily-task.txt
```

### 2. Verify cron configuration

Command:

```bash
crontab -l
```

Actual output:

```text
* * * * * /usr/bin/date >> /tmp/cron-test.txt 2>&1
0 2 * * * echo "Daily maintenance task executed successfully" >> /tmp/daily-task.txt
```

### 3. Test the target action manually

Command:

```bash
echo "Daily maintenance task executed successfully" >> /tmp/daily-task.txt
```

### 4. Inspect the output file

Command:

```bash
cat /tmp/daily-task.txt
```

Actual output:

```text
Daily maintenance task executed successfully
```

## Execution Evidence

- The daily cron schedule was successfully registered.
- The target command was manually executed.
- The output file was successfully created.
- The expected maintenance status message was written to the file.

## Result

Successfully configured a daily recurring cron job scheduled to execute at 02:00 AM.

The target action was manually tested and verified by inspecting `/tmp/daily-task.txt`.

Actual execution by the cron scheduler will be verified after the next scheduled 02:00 AM run.
