# Linux Process Management Task



## Step 1:This step launches a background CPU-intensive process using:

cat /dev/zero generates an infinite stream of zero bytes.

The output is redirected to /dev/null, which discards all data.

The & symbol runs the process in the background.
This creates a continuously running process that consumes CPU resources without producing visible output.
It is used to simulate a workload for testing process management operations.
```
cat /dev/zero > /dev/null &
```


## Step 2:his step displays detailed information about the running process.

The ps command is used to inspect active processes.
The -f option shows full details such as:

User

Process ID (PID)

Parent Process ID (PPID)

CPU usage time

Start time

Command executed

The -p option filters the output to show only the specific process using its PID.

This allows monitoring and inspection of a specific running process.
```
ps -fp 5184
```


## Step 3:This step saves the full detailed information of the process into a file named process_info.txt.

Output redirection (>) is used to store the command result inside a file instead of displaying it on the screen.

This is important for:

Documentation

Logging

Auditing

Troubleshooting

In DevOps practices, saving system outputs is essential for tracking and reporting.
```
ps -fp 5184 > process_info.txt
```


## Step 4:This step changes the scheduling priority (niceness value) of the running process.

The niceness value controls how much CPU time a process receives.

Niceness range:

-20 → Highest priority

19 → Lowest priority

Default value → 0

Setting the niceness value to 12 lowers the process priority, meaning it will receive less CPU time compared to higher-priority processes.
```
renice 13 -p 5184
```


## Step 5:This step verifies that the priority change was successfully applied.

The process information is displayed again, but this time showing:

PID

NI (niceness value)

Command

The output is appended to the existing process_info.txt file using >>.

Appending ensures that previous data is preserved while adding verification details.

Verification is a critical DevOps practice to confirm that configuration changes were applied correctly.
```
ps -o pid,ni,cmd -p 5184 >> process_info.txt
```


## Step 6:
his step terminates the running background process.

The termination signal (SIGTERM) is sent to the process, allowing it to shut down gracefully.

If the process does not terminate normally, a force termination signal (SIGKILL) can be used.

Terminating processes properly ensures:

System stability

Resource cleanup

Prevention of CPU overuse
```
kill 5184
```


## Step 7:his step verifies that the process is no longer running.

If no output is displayed, it confirms that the process was successfully terminated.

Verification is essential to ensure that system resources have been freed and no unwanted processes remain active.
```
ps -p 5184
```

