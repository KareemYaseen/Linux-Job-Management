# Task 3 - Audit and Verify One-Time Jobs

## Implementation

### Step 1 - List All Pending Jobs

Display all currently scheduled jobs in the `at` queue.

```bash
atq
```

### Step 2 - Identify the Job ID

Identify the Job ID associated with the previously submitted task.

```bash
atq
```

The first column represents the Job ID.

### Step 3 - Inspect the Scheduled Job

Replace `JOB_ID` with the actual job number.

```bash
at -c JOB_ID
```

### Step 4 - Wait for Scheduled Execution

Allow the scheduled execution time to elapse.

The job should execute automatically in the background.

### Step 5 - Inspect the /tmp Directory

List the contents of `/tmp` and check whether the output file exists.

```bash
ls -l /tmp
```

### Step 6 - Verify the Output File

Check that the file was successfully created.

```bash
ls -l /tmp/at-test.txt
```

Display the collected system information.

```bash
cat /tmp/at-test.txt
```

### Step 7 - Verify the Job Queue Again

```bash
atq
```

The successfully executed job should no longer appear in the pending queue.

## Verification

- **Scheduling Tool:** `at`
- **Queue Inspection:** `atq`
- **Job Identification:** Job ID from queue listing
- **Output Directory:** `/tmp`
- **Expected File:** `/tmp/at-test.txt`
- **File Verification:** `ls -l` and `cat`
- **Expected Queue State:** Previously executed job removed from pending queue.

## Result

The `at` job queue was inspected, and the scheduled job was identified using its Job ID. After the scheduled execution time elapsed, the output file was checked to verify successful job execution and system information collection.
