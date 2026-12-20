# Linux Troubleshooting Chain

A repeatable order to follow when something is broken. It links permissions (Day 4), processes (Day 5) and services (Day 6).

## The chain

```text
Something is broken
       |
Is the service running?        systemctl status SERVICE
       |
What is running?               ps aux / top
       |
Is the system overloaded?      free -h / uptime
       |
What do the logs say?          journalctl -u SERVICE -n 50
       |
Fix it
       |
Restart or reload              systemctl restart SERVICE
       |
Verify                         systemctl status SERVICE
```

## Step by step

| Step | Question | Commands |
|---|---|---|
| 1 | Is the service running? | `systemctl status SERVICE`, `systemctl is-active SERVICE` |
| 2 | What processes are running? | `ps aux`, `ps aux \| grep SERVICE`, `top` |
| 3 | Is the system overloaded? | `free -h`, `uptime`, `top` |
| 4 | What do the logs say? | `journalctl -u SERVICE -n 50`, `-f`, `-p err`, `--since "1 hour ago"` |
| 5 | What is the fix? | See the table below |
| 6 | Did it work? | `systemctl status SERVICE`, then check the logs again |

## Common fixes

| Problem | Check | Fix |
|---|---|---|
| "Permission denied" | `ls -l FILE`, `whoami`, `id` | `chmod`, `chown` or `chgrp` (smallest access that works) |
| Service not running | `systemctl status SERVICE` | `sudo systemctl start SERVICE` |
| Service gone after reboot | `systemctl is-enabled SERVICE` | `sudo systemctl enable SERVICE` |
| Process stuck or hogging CPU | `top`, `ps aux` | `kill PID` first, `kill -9 PID` only as a last resort |
| Config changed | Test the config (for Nginx: `sudo nginx -t`) | `sudo systemctl reload SERVICE` or `restart` |
| Package missing | `apt list --installed \| grep NAME` | `sudo apt install NAME` |

## Habits to keep
- Read the error message fully before typing anything.
- Change one thing at a time, then verify.
- Do not use `chmod 777` as a shortcut.
- Check logs before restarting, so the evidence is not lost.

## Next
Bash scripting: automate these checks into one health-check script.
