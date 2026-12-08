# Day 5: Job Control, Memory and System Load

## Foreground vs background jobs

A job is a command running in my shell. By default it runs in the **foreground** and holds the terminal until it finishes.

```bash
sleep 100          # runs in the foreground
```

Press `Ctrl + Z` to **suspend** it. The shell shows:

```text
[1]+  Stopped    sleep 100
```

Then:

```bash
jobs        # list jobs in this shell
bg %1       # resume job 1 in the background
fg %1       # bring job 1 back to the foreground
```

Start a job directly in the background with `&`:

```bash
sleep 100 &
```

Output like `[1] 1234` means job number 1 and PID 1234.

| Key / command | What it does |
|---|---|
| `Ctrl + Z` | Suspends the foreground job (paused, not stopped for good) |
| `Ctrl + C` | Sends an interrupt that usually ends the job |
| `jobs` | Lists jobs in the current shell |
| `bg %N` | Resumes job N in the background |
| `fg %N` | Brings job N to the foreground |
| `command &` | Starts the command in the background |

Note: `jobs` only shows jobs of the current shell. To see everything on the system, use `ps aux`.

## Memory: `free -h`

```bash
free -h
```

Example (values will differ on my machine):

```text
               total        used        free      shared  buff/cache   available
Mem:           7.7Gi       2.1Gi       3.2Gi       120Mi       2.4Gi       5.3Gi
Swap:          2.0Gi          0B       2.0Gi
```

How to read it:
- `total`: installed memory
- `used`: memory in use by programs
- `free`: completely unused memory
- `buff/cache`: memory Linux uses as cache. It can be freed when programs need it.
- `available`: the best estimate of memory available to start new programs

**Key idea:** Low `free` is often normal. Look at `available` first.

## System load: `uptime`

```bash
uptime
```

Example:

```text
17:30:20 up 2 days, 3:12, 1 user, load average: 0.25, 0.30, 0.28
```

It shows the current time, how long the system has been up, logged-in users, and the **load average** for the last 1, 5 and 15 minutes.

How to use the load average:
- Find the number of CPU cores with `nproc`.
- As a rough rule, a load average near or above the core count means the system is busy.
- Compare the three numbers: if 1-minute is much higher than 15-minute, the load is rising. If it is lower, it is calming down.

## Lab

```bash
sleep 300 &        # start a background job
jobs               # confirm it is running
sleep 200          # start another job in the foreground
# press Ctrl + Z
jobs               # one running, one stopped
bg %2              # resume the stopped job in the background
jobs
nproc              # number of CPU cores
free -h            # check memory
uptime             # check load
kill %1 %2         # clean up both jobs
```

## Key takeaways
- `Ctrl + Z` suspends, `Ctrl + C` interrupts.
- `&` starts a job in the background immediately.
- Read the `available` column in `free -h`, not just `free`.
- Compare load average with the CPU core count (`nproc`).
- Check `free -h` and `uptime` before guessing why a server is slow.

## Mistakes and notes
- I accidently put % instead of & and that is very common error we might use different buttons and sometimes we don't get answers and that's completely fine, everyone makes mistakes.

## Glimpse of my work
<img width="1920" height="982" alt="image" src="https://github.com/user-attachments/assets/05f73192-b377-4ed0-87eb-acc9f458a209" />
