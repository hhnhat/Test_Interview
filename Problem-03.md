# 1. Find the biggest directories
sudo du -sh /* 2>/dev/null | sort -hr | head -20

# 2. Drill into the usual suspects
sudo du -sh /var/* 2>/dev/null | sort -hr
sudo du -sh /var/log/* 2>/dev/null | sort -hr
sudo du -sh /var/cache/* 2>/dev/null | sort -hr

# 3. NGINX logs often >10 GB
sudo find / -xdev -type f -size +100M -exec ls -lh {} + 2>/dev/null | sort -hr | head -15

# 4. NGINX-specific checks
ls -lh /var/log/nginx/
sudo nginx -T | grep -E 'access_log|error_log|proxy_cache_path|cache'

# 5. Journal logs
journalctl --disk-usage

Likely Scenarios & Root Causes
Since this VM only runs NGINX, there are three high-probability culprits:

Scenario A: Log File Bloat (Most Likely)
By default, NGINX logs every request. On a high-traffic load balancer, access.log and error.log can grow to dozens of gigabytes in days if log rotation isn't configured correctly.

Impact: Performance degradation, eventual service crash, and inability to audit traffic.

Recovery: 
1.  Truncate the current logs: sudo truncate -s 0 /var/log/nginx/*.log.
2.  Check the Logrotate configuration in /etc/logrotate.d/nginx.
3.  Ensure logs are compressed (delaycompress) and old logs are deleted after a certain period.

Scenario B: Buffering and Caching Issues
If NGINX is configured to buffer large responses from upstream services to disk, or if it's acting as a content cache, the /var/lib/nginx/ directory can fill up.

Impact: Increased latency for users and "No space left on device" errors in the NGINX error log.

Recovery:

Clear the cache directory: sudo rm -rf /var/lib/nginx/proxy_cache/*.

Adjust proxy_max_temp_file_size in nginx.conf to limit how much can be written to disk.

If caching is necessary, consider mounting a separate, larger volume for the cache path.

Scenario C: System/Core Dumps
If NGINX or another system process has been crashing repeatedly, Ubuntu might be generating "core dumps" (large files representing memory state at the time of crash) in /var/crash or the root directory.

Impact: Rapid, "invisible" storage consumption that doesn't show up in standard log folders.

Recovery:

Delete files in /var/crash/.

Investigate the cause of the crashes using journalctl -xe.

**Prevention Strategy**
To ensure this doesn't happen again, I would implement the following:

Off-node Logging: Ship logs to a centralized stack (like ELK or Grafana Loki) and disable local access logging or keep only the last 24 hours.

Monitoring Alerts: Set a threshold alert at 80% usage rather than 99%.

Thin Provisioning Check: Ensure the cloud provider isn't reporting a "full" disk due to inode exhaustion (checked via df -i), which can happen if there are millions of tiny cache files.

use script below to automate clean up

#!/bin/bash

# Ensure script is run as root

if [[ $EUID -ne 0 ]]; then
   echo "This script must be run as root"
   exit 1
fi

echo "--- Starting NGINX Storage Troubleshooting & Cleanup ---"

# 1. Check for Inode exhaustion (common for cache-heavy NGINX)

echo "[1/4] Checking Inodes..."
df -i / | awk 'NR==2 {print "Inode Usage: " $5}'

# 2. Identify the top 5 largest files in /var/log

echo "[2/4] Finding largest log files..."
find /var/log -type f -exec du -h {} + | sort -rh | head -n 5

# 3. Safe Cleanup: Truncate NGINX logs
# Truncating is better than deleting because it doesn't break the file handle

echo "[3/4] Truncating NGINX logs..."
if [ -d "/var/log/nginx" ]; then
    find /var/log/nginx -type f -name "*.log" -exec truncate -s 0 {} +
    echo "NGINX logs truncated."
fi

# 4. Clear NGINX Proxy Cache (if it exists)

echo "[4/4] Checking NGINX Proxy Cache..."
CACHE_DIR="/var/lib/nginx/proxy_cache"
if [ -d "$CACHE_DIR" ] && [ "$(ls -A $CACHE_DIR)" ]; then
    echo "Clearing NGINX proxy cache..."
    rm -rf ${CACHE_DIR}/*
else
    echo "No proxy cache found or directory is empty."
fi

# 5. Final Status

echo "--- Cleanup Complete ---"
df -h /

