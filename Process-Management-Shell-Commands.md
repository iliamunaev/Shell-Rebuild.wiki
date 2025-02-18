## Shows active processes
```bash
ps aux
```
- a → Shows processes from all users.
- u → Displays user-friendly output.
- x → Includes processes not attached to a terminal.

### Output meaning 
__Column__ | __Meaning__
-- | --
USER | The owner of the process (who started it).
PID | Process ID (unique identifier for each process).
%CPU | Percentage of CPU time the process is using.
%MEM | Percentage of total memory the process is using.
VSZ | Virtual memory size (in KB).
RSS | Resident Set Size: Physical memory (RAM) usage in KB.
TTY | Terminal associated with the process (if any).
STAT | Process status (explained below).
START | When the process started.
TIME | Total CPU time the process has used.
COMMAND | The command that started the process.

### Example 1
```bash
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.8  0.1 166040 11244 ?        Ss   Feb17   6:16 /sbin/init
```
- USER: root → This process is owned by the root user. Since it's the first process in the system, it must run as root.
- PID: 1 → Process ID (PID): This is the very first process started by the Linux kernel after booting. It is the parent of all other processes in the system.
- %CPU: 0.8% → The percentage of CPU usage. 0.8% means it's using very little CPU, which is expected for a background system process.
- %MEM: 0.1% → The percentage of total memory (RAM) used by this process. 0.1% is a small amount, meaning it is not memory-intensive.
- VSZ: 166040 → Virtual Memory Size (VSZ) in kilobytes. This is the total memory allocated for this process, including swapped memory and shared libraries.
- RSS: 11244 → Resident Set Size (RSS) in kilobytes. This is the actual RAM used by the process (11MB). It excludes swapped-out memory.
- TTY: ? → TY (terminal): The ? means this process is not associated with a terminal. This is normal because init is a system process running in the background.
- STAT: Ss
  - S → Sleeping (waiting for something).
  - s → A session leader (i.e., a main process).
- START: Feb17 → This process started on February 17 when the system booted up.
- TIME: 6:16 → The total amount of CPU time this process has used: 6 minutes and 16 seconds. This means init has been running since system startup but doesn't need much CPU time.
- COMMAND: /sbin/init → The command that started this process. /sbin/init (or systemd on newer systems) is responsible for initializing the system and managing all other processes.

This is the first process (PID 1) started when Linux boots.
It manages all other system processes.

### Example 2
```bash
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
iliam     311405  0.0  0.0   7488  2280 pts/4    R+   11:49   0:00 ps aux
```
- USER: iliam → iliam is the owner of the process.
- PID: 311405 → The Process ID (PID) of this process, which uniquely identifies it.
- %CPU: 0.0 → The percentage of CPU time the process is currently using. 0.0 means it is using almost no CPU at the moment.
- %MEM: 0.0% → The percentage of total system memory used by this process. 0.0 means it's using an insignificant amount.
- VSZ: 7488 → Virtual Memory Size (VSZ) in kilobytes. This is the total memory allocated, including swapped-out pages and shared libraries.
- RSS: 2280 → Resident Set Size (RSS) in kilobytes. This is the actual memory in RAM used by the process (excluding swapped-out pages).
- TTY: pts/4 → Terminal associated with this process. pts/4 means it is running in pseudo-terminal 4 (likely an SSH session or a terminal multiplexer like tmux/screen).
- STAT: R+
  - R → Running (actively using CPU or ready to run).
  - '+' → This process is running in the foreground (associated with a terminal).
- START: 11:46 → The time when the process started. It started at 11:49 AM.
- TIME: 0:00 → The total CPU time this process has used. 0:00 means it hasn't used significant CPU time yet (it was executed very quickly).
- COMMAND: ps aux → The command that started this process. In this case, it is ps aux, meaning this process is actually the one printing the process table!

### STAT Column (Process State)
__Code__ | __Meaning__
-- | --
R | Running
S | Sleeping (idle, waiting for input)
D | Disk sleep (waiting for I/O)
T | Stopped (paused or debugging)
Z | Zombie (terminated but not cleaned up)
s | Session leader (started a new session)
l | Multi-threaded process
'+' | Foreground process

## Detect Zombie Processes
```bash 
ps aux | grep Z
```

