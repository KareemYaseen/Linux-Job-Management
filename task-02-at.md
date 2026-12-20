# Task 2 - Schedule a One-Time Task (at)

## Implementation

### Step 1 - Verify at Package Installation

```bash
rpm -q at
```

### Step 2 - Start and Enable atd Daemon

```bash
sudo systemctl enable --now atd
```

### Step 3 - Verify Service Status

```bash
systemctl status atd
```

### Step 4 - Schedule a One-Time Job

Submit the job non-interactively using standard input piping.

```bash
echo 'date >> /tmp/at-test.txt; uptime >> /tmp/at-test.txt; free -h >> /tmp/at-test.txt' | at now + 2 minutes
```

### Step 5 - Check Scheduled Jobs

```bash
atq
```

### Step 6 - Inspect Job Details

```bash
at -c JOB_ID
```

### Step 7 - Verify Execution

```bash
cat /tmp/at-test.txt
```

Check the queue again:

```bash
atq
```

## Verification

- **Package:** `at`
- **Service:** `atd`
- **Execution Type:** One-time scheduled task
- **Schedule:** 2 minutes after submission
- **Submission Method:** Standard input piping
- **Output File:** `/tmp/at-test.txt`
- **Expected State:** Job executed and removed from queue.

## Result

The one-time scheduled job was submitted non-interactively using the `at` command. Upon successful execution, system information was appended to `/tmp/at-test.txt`.
