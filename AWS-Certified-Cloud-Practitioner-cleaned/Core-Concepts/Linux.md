# Linux Essentials

## Filesystem

| Path | Purpose |
|---|---|
| `/` | Root of the filesystem |
| `/home` | User home directories |
| `/etc` | System configuration files |
| `/var/log` | Log files |
| `/tmp` | Temporary files |

## Common commands

```bash
ls -la            # list files, including hidden files, with details
cd /var/log       # change directory
chmod 755 file    # set permissions
chown user:group file  # change file ownership
ps aux            # list processes
top               # interactive process monitor
df -h             # display filesystem disk usage
```

Commands that change ownership or permissions may require elevated privileges, depending on the file and current user.

## Package management on Amazon Linux

The existing notes include these commands:

```bash
sudo yum update -y
sudo yum install -y httpd
sudo systemctl enable --now httpd
```

Confirm the package manager and service commands for the specific Amazon Linux version being used.
