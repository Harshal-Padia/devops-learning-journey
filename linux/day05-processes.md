# Day 5: Linux Processes

## What I learned
Every running program is a process with a unique PID (process ID). Day 5 was about seeing, monitoring and stopping processes.

## Viewing processes

```bash
ps              # processes in the current shell
ps aux          # all processes, with user, CPU and memory
ps -ef          # another common format
ps aux | grep nginx   # find a process by name
ps -u $USER     # my own processes
```

Important `ps aux` columns: USER, PID, %CPU, %MEM, VSZ, RSS, TTY, STAT, START, TIME, COMMAND.

## Live monitoring

```bash
top     # real-time CPU, RAM and process view (exit with q)
htop    # friendlier version of top (sudo apt install htop)
```

## Stopping processes

```bash
kill 1234       # polite request to stop (graceful)
kill -9 1234    # force stop, no cleanup
pkill nginx     # kill by name (careful: may match several processes)
```

| Command | What it does | When to use |
|---|---|---|
| `kill PID` | Asks the process to shut down cleanly | First choice |
| `kill -9 PID` | Forces immediate termination | Only if the process ignores `kill` |
| `pkill name` | Kills all processes matching a name | When you are sure of the match |

## Background and foreground jobs

```bash
sleep 100          # run in the foreground
# press Ctrl + Z   # suspend it
jobs               # list jobs
bg %1              # resume job 1 in the background
fg %1              # bring job 1 to the foreground
sleep 100 &        # start directly in the background
```

When you run `sleep 100 &`, the output `[1] 1234` means job number 1 with PID 1234.

## Priority

```bash
nice -n 10 sleep 100   # start with lower priority
ps -l                  # view nice values
```

## System resources

```bash
free -h    # memory usage in human-readable form
uptime     # time, uptime, users and load averages
```

## Lab: start, find and stop a process

```bash
sleep 300 &
jobs
ps aux | grep sleep
pgrep sleep
kill $(pgrep sleep)
ps aux | grep sleep     # confirm it is gone
free -h
uptime
top
```

## Process troubleshooting checklist
1. `ps aux` : what is running?
2. `top` : what uses CPU and memory?
3. `free -h` : how much memory is left?
4. `uptime` : what is the system load?
5. `kill PID` : stop the problem process, and use `kill -9` only as a last resort.

## Key takeaways
- Try `kill` before `kill -9`.
- Be careful with `pkill`, since it can match more than one process.
- Check resources (`top`, `free -h`, `uptime`) before guessing at the problem.

## Glimps of my work
<img width="1323" height="1006" alt="Screenshot 2026-12-04 140859" src="https://github.com/user-attachments/assets/baa49540-8376-46cf-bfc4-e7e03a9ab9b3" />
<img width="1492" height="965" alt="Screenshot 2026-12-04 140932" src="https://github.com/user-attachments/assets/5b791a1f-f8f7-4f4d-aa47-81107fb49ebb" />
<img width="1311" height="247" alt="Screenshot 2026-12-04 140944" src="https://github.com/user-attachments/assets/64b61a14-71bc-4ce6-9f44-d364eaa432cc" />
