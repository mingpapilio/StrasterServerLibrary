# Straster servers maintenance document

| Field | Details |
|---|---|
| Author | Ming Liu|
| Last updated | ![Last updated](https://img.shields.io/github/last-commit/mingpapilio/StrasterServerLibrary/main?path=Maintenance%2FMaintenanceNotes_v1.md&label=updated&color=blue) |
| Version | 1.1.0 |
| Scope | Notes for admin to manage servers |

<br><br>

# 1. Regular maintenance
## 1.1 System updates
```bash
# Standard commands
sudo apt update
sudo apt upgrade
# In case of missing anything, you can also try 
sudo apt-get update
sudo apt-get upgrade

# Clean up Jupyter trash
# Source: https://stackoverflow.com/questions/63498851/how-to-free-up-disk-space-when-deleting-files-from-jupyter-notebook
sudo rm -rf $HOME/.local/share/Trash/files

# Reboot the machine
sudo reboot
```
## 1.2 Update system messages
```bash
# Modify general message
sudo nano /etc/motd
# 'ctrl+ x' to exit, then press 'y' to save changes
```
## 1.3 Emergency
``` bash
# Kill a process with sudo access
sudo pkill PROCESS_ID
```

## 1.4 Password reset
``` bash
# List all users
awk -F: -v min="$(awk '/^UID_MIN/ {print $2}' /etc/login.defs)" \
'$3 >= min && $3 < 65534 {printf "%-20s UID=%-6s HOME=%-25s SHELL=%s\n", $1, $3, $6, $7}' /etc/passwd

# Reset password
sudo passwd $USER
```

## 1.5 Storage health check (fosterstorage only)
```bash
# Run routine health check
sudo fosterstorage-health

# Save a timestamped report for future comparison
mkdir -p ~/health-reports
sudo fosterstorage-health | tee ~/health-reports/health-$(date +%F_%H%M%S).txt
```
The script checks SMART health, disk temperatures, corrected and uncorrected errors, storage mounting, failed services and storage-related kernel warnings.

- **OK:** No concerning indicators detected.
- **WATCH:** Corrected errors; monitor changes over time.
- **REVIEW:** Potential problems or incomplete diagnostic information.

Run monthly and before/after major maintenance. RAID redundancy and controller cache health require separate checks via PERCCLI or iDRAC.

# 2. Adding users
## 2.1 StrasterTower
```bash
sudo adduser $USER
# Assign people to user groups
sudo /usr/local/sbin/assign_lab_group.sh $USER $GROUP
```

## 2.2 FosterStorage
```bash
## Connect to FosterStorage
ssh ming@192.168.50.10
## Add a user
sudo add_storage_user.sh $USER
```

# 3. Data migration between servers

## 3.1 Transfer data from StrasterTower to FosterStorage

Run the following commands on StrasterTower. Make sure that the source
files are no longer being modified by users or running processes.

Start a tmux session to prevent interruptions caused by disconnection.

```bash
tmux new -s data_transfer
```

Define the transfer parameters. Modify these for each migration.

```bash
# Transfer parameters
SOURCE="/drives/12tb_foster/lord_ecoli/upload_fastq/FES_fastq"
TARGET="/drive/personal/lord_ecoli/FES_fastq"
RECIPIENT="lord_ecoli"
REMOTE="ming@192.168.50.10"
```

## 3.2 Check and prepare the directories

```bash
# Check source directory and data size
sudo ls -ld "$SOURCE"
sudo du -sh "$SOURCE"

# Check available storage and destination directory
ssh "$REMOTE" "df -h /drive; ls -lah '$TARGET'"
```

Confirm that the destination has sufficient storage capacity and does
not contain unrelated files before proceeding.

```bash
# Create the destination if it does not exist
# Temporarily assign ownership to the administrator
ssh -t "$REMOTE" "sudo mkdir -p '$TARGET' && \
    sudo chown ming:'$RECIPIENT' '$TARGET'"
```

## 3.3 Transfer the files

```bash
sudo rsync -ah --no-owner --no-group --partial --info=progress2 \
    "$SOURCE/" \
    "$REMOTE:$TARGET/"
```

The trailing slashes ensure that the contents of the source directory
are transferred without creating an additional nested directory.

- `-a`: preserve directory structure, permissions and timestamps.
- `-h`: display human-readable file sizes.
- `--no-owner --no-group`: do not preserve source ownership.
- `--partial`: retain partially transferred files if interrupted.
- `--info=progress2`: display overall transfer progress.

Detach from tmux using `Ctrl+B`, followed by `D`.
Reconnect to the session using:

```bash
tmux attach -t data_transfer
```

If the transfer is interrupted, rerun the same rsync command.

## 3.4 Validate the transferred files

Perform checksum-based validation after the transfer is completed.

```bash
sudo rsync -ahnc --no-owner --no-group --itemize-changes --delete \
    "$SOURCE/" \
    "$REMOTE:$TARGET/"

# Check the exit status immediately afterwards
echo $?
```

- `-n`: dry run; no files are modified or deleted.
- `-c`: compare file contents using checksums.
- `--itemize-changes`: report discrepancies.
- `--delete`: identify unexpected files at the destination.

No output and an exit status of `0` indicate successful validation.

Do not proceed if discrepancies or errors are reported.
Never remove the dry-run option (`-n`) from this validation command.

## 3.5 Restore ownership and verify user access

```bash
# Restore ownership to the recipient
ssh -t "$REMOTE" \
    "sudo chown -R '$RECIPIENT:$RECIPIENT' '$TARGET'"

# Check file ownership and directory access
ssh -t "$REMOTE" \
    "sudo -u '$RECIPIENT' ls -lah '$TARGET'"

# Check recursively for inaccessible files or directories
ssh -t "$REMOTE" "sudo -u '$RECIPIENT' find '$TARGET' \
    \( -type f ! -readable -o \
    -type d \( ! -readable -o ! -executable \) \) -print"
```

The final command should produce no output or permission errors.

## 3.6 Remove the original files (optional)

Only proceed after successful checksum validation, ownership restoration
and confirmation that the recipient can access the transferred data.

```bash
# Display the source directory before deletion
echo "$SOURCE"

# Remove the original directory with interactive confirmation
sudo rm -rI -- "${SOURCE:?}"

# Check available storage afterwards
df -h /drives/12tb_foster
```

Retain any download scripts, sample metadata or other relevant
documentation outside the transferred directory.

# 4. Set up microscope computer connections

Configure the FosterStorage-facing Ethernet adapter with subnet mask `255.255.255.0`; leave gateway and DNS blank.

| Computer | Computer IP | FosterStorage IP |
|---|---|---|
| Petunia | `192.168.51.20` | `192.168.51.10` |
| Trillion | `192.168.52.20` | `192.168.52.10` |
| 42 | `192.168.53.20` | `192.168.53.10` |
| Seshat | `192.168.54.20` | `192.168.54.10` |

Create two desktop shortcuts on each computer, replacing `X` with its subnet number.

**Open FosterStorage:**

~~~text
\\192.168.X.10\FosterStorage
~~~

**Logout FosterStorage:**

~~~text
cmd.exe /c "net use \\192.168.X.10\FosterStorage /delete /y"
~~~

The shortcuts do not store passwords. Samba sessions end after using the logout shortcut or rebooting/logging out of Windows. Each computer must use its corresponding FosterStorage IP.

# 5. View users' past activities 

## 5.1 Login records
Show the last 10 sessions (change 10 to other numbers, or just `last` for the full history since the beginning)

```bash
last -n 10
```
## 5.2 Authentication records on Samba

~~~bash
sudo grep -Rh '^  Auth:' /var/log/samba/log.* | perl -ne '
BEGIN {
    %mon = (Jan=>"01",Feb=>"02",Mar=>"03",Apr=>"04",May=>"05",Jun=>"06",
            Jul=>"07",Aug=>"08",Sep=>"09",Oct=>"10",Nov=>"11",Dec=>"12");
    printf "%-20s %-12s %-16s %-20s %s\n",
           "TIME (UTC)", "USER", "STATUS", "WORKSTATION", "CLIENT IP";
}
if (/user \[[^\]]+\]\\\[([^\]]+)\].*?at \[\w+,\s+(\d{1,2})\s+(\w+)\s+(\d{4})\s+(\d{2}:\d{2}:\d{2})(?:\.\d+)?\s+UTC\].*?status \[([^\]]+)\].*?workstation \[([^\]]+)\].*?remote host \[ipv4:([^:\]]+):/) {
    printf "%04d-%s-%02d %-8s %-12s %-16s %-20s %s\n",
           $4, $mon{$3}, $2, $5, $1, $6, $7, $8;
}'
~~~

This displays the authentication time, Samba username, status, workstation and client IP. `NT_STATUS_OK` indicates successful authentication.

# 6. Source code for the welcome message
```bash
# Dynamic storage display
sudo nano /etc/update-motd.d/99-custom
## Inside the file
#!/bin/sh
echo "SYSTEM DISK USAGE"
printf "%-20s %-7s %-7s %-5s\n" "Location" "Size" "Used" "Use%"
df -h --output=target,size,used,pcent / /drives/4tb /drives/12tb_foster /drives/12tb_stracy | tail -n +2 | \
while read -r target size used pcent; do
    printf "%-20s %-7s %-7s %-5s\n" "$target" "$size" "$used" "$pcent"
done
echo
## Check displays
sudo run-parts /etc/update-motd.d/

# Modify general message
sudo nano /etc/motd

--------------------------------------------------------
|                                                      |
|        ✨  Welcome to Straster Tower!!  ✨         |
|                                                      |
|  A few reminders:                                    |
|  - Please always change directory by                 |
|                cd /drives/4tb/$USER               |
|  - DO NOT install any R packages yourself (contact   |
|    Ming or Laura and we will do it for you)          |
|  - Contact us whenever you are adding large files    |
|    (>0.5 TB)                                         |
|  - Only use 30 threads if your task lasts > 1 day    |
|                                                      |
|               Next maintenance session:              |
|                                                      |
|               XX:XX - XX:XX PM  DD  MMM              |
|                                                      |
--------------------------------------------------------
```

# 7. Upgrade and additional notes

- The best RAM model: DDR5 ECC RDIMM (probably 4x128GB would be the best value over 8 sockets).
- To check how many process a user can have: `cat /etc/security/limits.d/*.conf | grep -i nproc` (currently set to 2048 and 4096 for soft and hard limits)

