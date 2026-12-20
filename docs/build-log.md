# build log

| Date | What I did | Decision or bug | Why / fix |
|---|---|---|---|
| Dec 18 | Picked hardware | ProDesk 600 G3 16GB over EliteDesk 8GB WiFi | RAM matters more than built-in WiFi, added a USB adapter |
| Dec 18 | Set up repo, Tailscale account, Mac on Tailscale | | |
| Dec 19 | BIOS: After Power Loss = Power On, USB boot on, Fast Boot off | F10 kept getting skipped | Fast Boot was on |
| Dec 19 | Installed Ubuntu Server 26.04.1 over WiFi | "Unable to find a medium containing a live file system" | USB dropped mid boot, switched ports |
| Dec 19 | First boot checks, SMART healthy | Root volume only 100G of 238G | lvextend -r -l +100%FREE, now 232G |
| Dec 19 | Netplan with ethernet + saved WiFi networks | optional: true, route metrics 100/600 | no boot hang unplugged, ethernet wins when plugged in |
| Dec 19 | SSH keys only, password login off | named 01-homelab.conf | sshd uses the first value it reads, so it beats the installer's file |
| Dec 19 | Tailscale on the box, key expiry off | power loss reboot test passed | box boots itself, joins WiFi, reachable with ssh homelab |
| Dec 20 | Box offline at new location | WiFi adapter wasn't plugged in | Plugged it in, joined the saved network on its own |
| Dec 20 | Moved scrapbook media off AWS onto the box | S3 bucket was deleted (NoSuchBucket) | Restored 758 files from local copies, served with Caddy + Tailscale Funnel |
| Dec 20 | Nightly rclone backup to Google Drive (systemd timer) | rclone's shared Google login hit rate_limit_exceeded | Made my own OAuth client and published it, since testing mode tokens expire every 7 days |
