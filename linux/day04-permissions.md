# Day 4: Linux Permissions

## What I learned
Every file and folder in Linux has an owner, a group, and "others". Permissions control who can read, write, or run it.

## Reading permissions with `ls -l`

```bash
ls -l
```

Example output:

```text
-rwxr-xr--  1 user devops 1200 Sep 28 deploy.sh
```

Breaking down `-rwxr-xr--`:

| Part | Who | Permissions |
|---|---|---|
| rwx | Owner | read, write, execute |
| r-x | Group | read, execute |
| r-- | Others | read only |

## Permission values

| Letter | Meaning | Number |
|---|---|---|
| r | read | 4 |
| w | write | 2 |
| x | execute | 1 |

Add the numbers for each set. For example, rwx = 4 + 2 + 1 = 7, and r-x = 4 + 1 = 5.

## Common `chmod` values

| Number | Owner | Group | Others | Typical use |
|---|---|---|---|---|
| 600 | rw- | --- | --- | Private files, credentials |
| 644 | rw- | r-- | r-- | Normal files, config files |
| 700 | rwx | --- | --- | Owner-only scripts |
| 750 | rwx | r-x | --- | Owner and group can run, others blocked |
| 755 | rwx | r-x | r-x | Executable scripts |

## Symbolic `chmod`

```bash
chmod u+x script.sh    # add execute for the owner
chmod g+w file.txt     # add write for the group
chmod o-r file.txt     # remove read from others
chmod a+x script.sh    # add execute for everyone
```

`u` = user/owner, `g` = group, `o` = others, `a` = all

## Changing owner and group

```bash
sudo chown user file.txt                # change owner
sudo chown user:group file.txt          # change owner and group
sudo chown -R user:group deployment/    # recursive, for a folder and everything in it
sudo chgrp devops deployment/           # change group only
```

Quick difference:
- `chmod` changes permissions
- `chown` changes the owner
- `chgrp` changes the group

## Who am I?

```bash
whoami    # current user
id        # user ID, group ID, and groups
groups    # groups the user belongs to
```

## Lab: deployment folder

Create the structure:

```bash
mkdir -p ~/devops-learning/linux/day04/deployment/{app,config,logs,scripts}
touch ~/devops-learning/linux/day04/deployment/app/app.py
touch ~/devops-learning/linux/day04/deployment/config/config.conf
touch ~/devops-learning/linux/day04/deployment/logs/app.log
touch ~/devops-learning/linux/day04/deployment/scripts/deploy.sh
```

Set permissions:

```bash
chmod 755 ~/devops-learning/linux/day04/deployment/scripts/deploy.sh
chmod 640 ~/devops-learning/linux/day04/deployment/config/config.conf
chmod 640 ~/devops-learning/linux/day04/deployment/logs/app.log
```

Check the result:

```bash
ls -l ~/devops-learning/linux/day04/deployment/scripts/deploy.sh
ls -l ~/devops-learning/linux/day04/deployment/config/config.conf
```

Why these values:
- `deploy.sh` is 755 so it can be run.
- `config.conf` and `app.log` are 640 so only the owner can edit them and the group can read them.

## Key takeaways
- Read `ls -l` first, before changing anything.
- Use the least permission that works. Avoid `chmod 777`.
- "Permission denied" usually means: check the owner, the group, and the permission bits.

##  Mistakes and notes

### Mistake: “Permission denied.”  When running a script

I created deploy.sh and tried to run it:

```bash
./deploy.sh
bash: ./deploy.sh: Permission denied
```

**Cause:** The file had no execute permission. `ls -l` showed `-rw-r—r--`, with no `x` anywhere.

**How I debugged it:**

```bash
Ls -l            <img width="1088" height="1010" alt="Screenshot 2026-11-27 105150" src="https://github.com/user-attachments/assets/f00c501e-9ec0-4e2d-b1b6-dc717ec3f28f" />
     # check permission
whoami                # confirm user
chmod 755 deploy.sh   # owner: rwx, user and other: r-x
./deploy.sh           # works
```

**Why not `chmod 777` works**
That fixes almost everything but It comes with huge cost, on real server any user or process can change your script and that’s not ideal.

**my rule for “Permission denied.”: **
1.	Check the permission with `ls -l`
2.	Check who am I with `whoami`
3.	Check owner and group and fix it with `chown` and `chgrp` only when needed
4.	Check permissions with the smallest set that works.

## Glimpse of my Lab work
<img width="1781" height="998" alt="Screenshot 2026-12-02 102843" src="https://github.com/user-attachments/assets/68ba556a-b63e-4856-b17e-d5b49faffec4" />

