# Day 6: Reading Logs with journalctl

## What it is
`journalctl` reads the logs collected by systemd's journal. It is the first place to look when a service fails.

Note: to see all system logs, run it with `sudo` (or be in the `adm` or `systemd-journal` group).

## Core commands

```bash
journalctl                          # all logs
journalctl -u nginx                 # logs for one service (unit)
journalctl -u nginx -n 50           # last 50 lines
journalctl -u nginx -f              # follow live (like tail -f)
journalctl -u nginx --since today   # logs since the start of today
journalctl -u nginx --since "1 hour ago"
journalctl -u nginx --since "2026-12-15 10:00:00" --until "2026-12-15 12:00:00"
journalctl -u nginx -p err          # errors and more severe messages
```

## Flag cheat sheet

| Flag | Meaning |
|---|---|
| `-u SERVICE` | Show logs for one unit (service) |
| `-n 50` | Show only the last 50 lines |
| `-f` | Follow new log lines live (exit with `Ctrl + C`) |
| `--since` | Show logs from a given time |
| `--until` | Show logs up to a given time |
| `-p err` | Filter by priority: errors and more severe |

## Combining flags

```bash
sudo journalctl -u nginx -n 100 -p err
sudo journalctl -u nginx --since "30 minutes ago" -f
```

## Lab

```bash
sudo systemctl status nginx
sudo journalctl -u nginx -n 20
sudo journalctl -u nginx --since "1 hour ago"
sudo journalctl -u nginx -f          # in one terminal
sudo systemctl restart nginx         # in another terminal, then watch the logs react
sudo journalctl -u nginx -p err
```

## Practice: break something on purpose
1. Run `sudo nginx -t` to confirm the config is valid.
2. Make a small, deliberate mistake in a copy of the config, or stop the service.
3. Check `systemctl status nginx`, then `journalctl -u nginx -n 30`.
4. Fix it and verify with `systemctl status nginx`.

Only practice breaking things on a test machine, never on a server that matters.

## Troubleshooting chain

```text
systemctl status SERVICE -> ps aux / top -> free -h / uptime
-> journalctl -u SERVICE -> fix -> restart or reload -> verify
```

## Key takeaways
- Use `-u` to focus on one service instead of reading everything.
- Use `-f` to watch logs live while you restart or test.
- Use `--since` and `-p err` to cut through noise.
- Always check `systemctl status` before diving into logs.

## Glimpse of my work
<img width="1098" height="1003" alt="Screenshot 2026-12-18 161739" src="https://github.com/user-attachments/assets/1b0934e4-43b5-47ad-8156-35f9d506d5ef" />
<img width="1103" height="1007" alt="Screenshot 2026-12-18 161718" src="https://github.com/user-attachments/assets/db1dedca-80b8-4102-98be-20569cb079e2" />

