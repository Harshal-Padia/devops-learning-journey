# Day 6: Packages and Services (apt + systemctl)

## How the pieces fit together

| Tool | Job |
|---|---|
| `apt` | Installs and removes software |
| `systemd` | Manages services |
| `systemctl` | Controls services |
| `journalctl` | Reads service logs |

## apt basics

```bash
sudo apt update              # refresh package info (does NOT upgrade anything)
sudo apt upgrade             # upgrade installed packages
sudo apt install nginx       # install a package
sudo apt remove nginx        # remove the package, keep config files
sudo apt purge nginx         # remove the package and its config files
sudo apt autoremove          # remove unused dependencies
apt search nginx             # search packages
apt show nginx               # package details
apt list --installed | grep nginx   # check if installed
```

## systemctl essentials

```bash
systemctl status nginx          # is it running? (most important command)
sudo systemctl start nginx      # start now
sudo systemctl stop nginx       # stop now
sudo systemctl restart nginx    # stop, then start
sudo systemctl reload nginx     # reload config without a full restart (if supported)
sudo systemctl enable nginx     # start automatically at boot
sudo systemctl disable nginx    # do not start at boot
sudo systemctl enable --now nginx   # enable and start in one step
systemctl is-active nginx       # active / inactive
systemctl is-enabled nginx      # enabled / disabled
systemctl list-units --type=service
systemctl list-unit-files | grep nginx
```

## start vs enable

| | Affects now | Affects next boot |
|---|---|---|
| `start` / `stop` | Yes | No |
| `enable` / `disable` | No | Yes |

- A service can be **running but disabled**: it works now, but will not come back after a reboot.
- A service can be **enabled but stopped**: it will start at the next boot, but is not running now.

Note: on Ubuntu and Debian, installing Nginx usually starts and enables it automatically. To see the difference for myself, I stop and disable it first, then check each state.

## restart vs reload

- `restart`: full stop and start, with a short downtime.
- `reload`: applies the new configuration without dropping the service. Not every service supports it.
- Before reloading Nginx, test the config: `sudo nginx -t`

## Lab: Nginx from install to logs

```bash
sudo apt update
sudo apt install nginx

systemctl status nginx
systemctl is-active nginx
systemctl is-enabled nginx

# see start vs enable for myself
sudo systemctl stop nginx
sudo systemctl disable nginx
systemctl is-active nginx       # inactive
systemctl is-enabled nginx      # disabled

sudo systemctl enable --now nginx
systemctl is-active nginx       # active
systemctl is-enabled nginx      # enabled

curl -I http://localhost        # check that the web server responds
sudo systemctl restart nginx
sudo journalctl -u nginx -n 20  # last 20 log lines
```

## Troubleshooting chain

```text
Something is broken
  -> systemctl status SERVICE      (is it running?)
  -> ps aux / top                  (what is running, what is heavy?)
  -> free -h / uptime              (is the system overloaded?)
  -> journalctl -u SERVICE         (what do the logs say?)
  -> fix
  -> restart or reload
  -> systemctl status SERVICE      (verify)
```

## Key takeaways
- `start` is for now. `enable` is for boot. `enable --now` does both.
- `apt update` refreshes the list. `apt upgrade` installs the updates.
- `purge` removes config files too. `remove` does not.
- Check `status` first, then read the logs.

## Mistakes and notes
- I accidently start running te program at "apt show nginx" while command was still running.

## Glimpse of my work
<img width="1310" height="962" alt="Screenshot 2026-12-14 164111" src="https://github.com/user-attachments/assets/f665fe93-5c78-44f1-a6a6-316004b96744" />
<img width="1331" height="975" alt="Screenshot 2026-12-14 164149" src="https://github.com/user-attachments/assets/dd81bb9b-5dc3-44f2-bbf4-41bb77c6ade2" />
