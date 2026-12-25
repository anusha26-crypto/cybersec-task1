# Linux Cheat Sheet

| Command | Use |
|---|---|
| `pwd` | Show current folder |
| `ls -la` | List all files with details |
| `cd <dir>` / `cd ..` | Move into / up a folder |
| `chmod 755 file` | Owner rwx, others r-x |
| `chmod +x script.sh` | Make executable |
| `sudo chown user:group file` | Change owner |
| `sudo apt update` | Refresh package list |
| `sudo apt install <pkg>` | Install a package |
| `dpkg -l` | List installed packages |
| `ip a` / `ifconfig` | Show IP addresses |
| `ping -c 4 <ip>` | Test connectivity |
| `ss -tuln` / `netstat -tuln` | Show listening ports |
| `traceroute <host>` | Show network path |

Permission numbers: read = 4, write = 2, execute = 1.
