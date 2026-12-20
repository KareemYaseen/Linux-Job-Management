# Task 1 - Inspect atd Daemon State

## Objective
Verify that the at package is installed
and the atd daemon is active.

## Implementation

1. Checked package installation using rpm -q at.
2. Verified the executable using which at.
3. Inspected the daemon using systemctl status atd.
4. Started the daemon if inactive.
5. Enabled automatic startup using systemctl.

## Verification

- Package: at
- Service: atd
- Expected State: active (running)
- Startup Configuration: enabled

## Result

The atd daemon is configured and ready
to execute one-time scheduled jobs.