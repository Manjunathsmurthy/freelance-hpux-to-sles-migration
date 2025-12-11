# SLES Kernel Tuning for HPUX Migration

## Overview

This document provides essential kernel parameter configurations for SLES systems after HPUX migration. These parameters are critical for maintaining application performance and stability.

## Critical Kernel Parameters

### Shared Memory (IPC) Configuration

```bash
# For Large Database Instances (64GB+)
kernel.shmmax = 68719476736      # 64GB max shared memory segment
kernel.shmall = 16777216          # Total shared memory (in pages)
kernel.shmmni = 4096              # Max number of memory segments

# For Medium Instances (32GB)
kernel.shmmax = 34359738368
kernel.shmall = 8388608
kernel.shmmni = 2048
```

### Message Queue Configuration

```bash
kernel.msgmax = 65536             # Max message size
kernel.msgmnb = 65536             # Max message queue size
kernel.msgmni = 4096              # Max message queues
```

### Semaphore Configuration

```bash
kernel.sem = 250 32000 100 128   # semmsl semmns semopm semmni
```

### File System Parameters

```bash
fs.file-max = 6815744             # Max open files system-wide
fs.aio-max-nr = 1048576           # Max async I/O requests
fs.inotify.max_user_watches = 524288
```

### Network Configuration

```bash
net.ipv4.tcp_max_syn_backlog = 8192
net.core.somaxconn = 4096
net.ipv4.ip_local_port_range = 1024 65000
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_fin_timeout = 30
```

### Process Limits

```bash
kernel.pid_max = 4194303
kernel.threads-max = 1000000
```

## Setting Parameters Permanently

Edit `/etc/sysctl.conf` and add the parameters, then apply:

```bash
sudo sysctl -p
```

## Verification

Verify current settings:

```bash
sysctl kernel.shmmax
sysctl kernel.file-max
sysctl fs.aio-max-nr
```

## Per-Process Limits

Edit `/etc/security/limits.conf`:

```bash
* soft nofile 65536
* hard nofile 65536
* soft nproc 8192
* hard nproc 8192
* soft memlock unlimited
* hard memlock unlimited
```

## Ulimit Settings

```bash
ulimit -n 65536  # Open files
ulimit -u 8192   # Max processes
ulimit -l unlimited  # Locked memory
```

## Database-Specific Tuning

### Oracle Database
```bash
kernel.shmmax = 68719476736
kernel.shmall = 16777216
fs.aio-max-nr = 3145728
fs.file-max = 6815744
```

### SAP Systems
```bash
kernel.shmmax = 68719476736
kernel.shmmni = 4096
net.core.somaxconn = 10000
net.ipv4.tcp_max_syn_backlog = 10000
```

## Performance Monitoring

Monitor IPC usage:
```bash
ipcs -l  # Check limits
ipcs     # Check usage
```

## Troubleshooting

### Issue: "Cannot allocate memory" errors
**Solution**: Increase kernel.shmmax and kernel.shmall

### Issue: "Too many open files"
**Solution**: Increase fs.file-max and ulimit -n

### Issue: Database connection pool exhaustion
**Solution**: Adjust semaphore and message queue limits

## References

- SLES Kernel Parameters Guide
- Database Vendor Documentation
- Migration Best Practices Document
