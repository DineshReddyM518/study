# Essential Linux Commands: A Structured Overview

## Access and Navigation 🧭

ssh user@server connects to a remote Linux machine.

pwd shows the current directory; cd changes directories.

ls, ls -l, and ls -a list files, detailed information, and hidden files.

### Create and Manage Files

touch creates files; mkdir creates directories.

cp copies files; mv moves or renames them.

rm deletes files; rmdir removes empty directories; rm -r removes directories and their contents.

### Read and Edit Files

cat prints a file; less views it page by page; head and tail show its beginning and end.

echo prints text or redirects it into a file.

nano and vim are terminal text editors. In vim, i begins insertion; Esc, then :wq, saves and exits.

## Users and Command Help 👤

whoami identifies the current user; su username switches users; exit leaves a shell or session.

adduser creates a user; sudo runs a command with elevated privileges; passwd changes a password.

finger username displays user information, if installed.

### Find Help and Command Locations

man command opens a command's manual; press q to exit.

whatis command gives a brief description.

which command finds a command's executable; whereis command locates related files.

## Packages and File Transfer 📦

sudo apt update refreshes package information on Debian-based systems.

sudo apt install package installs a package; other distributions use different package managers, such as yum.

wget URL and curl URL retrieve content from the internet; redirect output with &gt;.

### Compress and Compare Files

zip creates compressed archives; unzip extracts them.

cmp file1 file2 identifies whether files differ; diff file1 file2 shows the differences.

sort orders input, such as lines from a file.

## Search, Permissions, and File Links 🔎

find path -name pattern searches for files; it can also locate hidden files, empty directories, or executables.

chmod +x file makes a file executable; chown user file changes its owner.

ln -s target link creates a symbolic link.

### Remove or Conceal File Contents

shred file overwrites a file to make recovery harder.

clear clears the terminal display.

Use destructive commands such as rm -r and shred carefully.

## Networking and Firewall Tools 🌐

ip address displays network interfaces and addresses; ifconfig is an older alternative.

ping -c count host tests connectivity; traceroute host shows the route to a destination.

grep filters text; awk extracts or processes selected fields, including command output.

### DNS, Ports, and Firewall

DNS information may be available in /etc/resolv.conf or through resolvectl status.

ss -tulpen shows listening sockets and network details; netstat is an older alternative.

ufw allow port, ufw status, and ufw enable manage the uncomplicated firewall.

## System Information and Processes ⚙️

uname -a displays system details; neofetch presents system information in a formatted display.

free reports memory usage; df -h shows disk space; ps aux lists processes.

top and htop monitor running processes; history displays previously entered commands.

### Services and Shutdown

systemctl manages services on systems using systemd; service is used on some other systems.

kill PID sends a signal to a process; pkill name targets processes by name.

reboot restarts the machine; shutdown powers it down, with options to schedule or perform the action immediately.

