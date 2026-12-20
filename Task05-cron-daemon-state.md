# Task 5: Inspect cron Daemon State

## Objective
Verify the operational status of the cron daemon and ensure that it is active and running in the background.

## Implementation

### 1. Check cron service status
```bash
sudo systemctl status crond
```

### 2. Start and enable cron
```bash
sudo systemctl enable --now crond
```

### 3. Verify service status
```bash
systemctl is-active crond
systemctl is-enabled crond
```

### 4. Verify background process
```bash
pgrep -a crond
```

## Execution Evidence

### Service Status
enabled

### Active Status
active


## Result

The cron daemon was successfully verified as active and running in the background. The service is enabled to start automatically during system boot.

