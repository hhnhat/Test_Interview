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


#	Root Cause (Expected Scenario)	Impact	Recovery Steps (safe order)
1	NGINX access.log / error.log exploded (most common by far) High traffic + no buffer + logrotate failed or never configured properly	• NGINX keeps writing → disk fills • New connections may still work but logging fails 
• apt, systemd services start failing • Possible partial outage if disk full prevents writes	1. sudo truncate -s 0 /var/log/nginx/*.log (safe, keeps file open) 
2. sudo nginx -s reopen (forces NGINX to re-open logs) 
3. Fix logrotate (see below)
2	Logrotate is broken (very common on Ubuntu 24.04 systemd) PrivateTmp=true in /usr/lib/systemd/system/logrotate.service or missing postrotate USR1 signal	Logs rotate on disk but NGINX keeps writing to the old (now renamed) file → grows forever	1. sudo systemctl edit logrotate.service → add [Service] PrivateTmp=false 
2. sudo systemctl daemon-reload 
3. Test: sudo logrotate -f /etc/logrotate.d/nginx 
4. Add copytruncate as temporary safety if needed
3	NGINX proxy cache enabled (even on "load balancer") proxy_cache_path in config without max_size= or purge policy	Cache files in /var/cache/nginx/ grow without limit	1. sudo rm -rf /var/cache/nginx/* (safe on load balancer) 
2. Add to nginx.conf: proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=my_cache:10m max_size=2g;
4	Systemd journal too big	journalctl logs never vacuumed	sudo journalctl --vacuum-time=7d --vacuum-size=500M
5	Docker (if you are using containerized NGINX)	Container logs + overlay2 layers	sudo docker system prune -a --volumes -f sudo docker logs --tail 1000 <nginx-container> > /dev/null (or use log driver json-file with max-size)
6	APT / Snap cache (Ubuntu 24.04 default behavior)	Old packages + snaps	sudo apt clean && sudo apt autoremove -y sudo snap clean (or remove unused snaps)

