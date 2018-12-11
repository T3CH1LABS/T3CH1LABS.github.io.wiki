Welcome to the T3CH1LABS.github.io wiki!

**# NMAP Commands to save time **

**# Find Printers with NMAP **

nmap -O 192.168.1.0/24 -oG - | grep printer >> 192NetPrinter.csv 

**# Find LIVE Hosts **

nmap -sP -oA Branches/192Network 192.168.1.0/24 

**# Find all hosts in the network **

nmap -n -sn 192.168.1.0/24 -oA ping-sweep -v10 --stats-every 15s 

**# Extract live hosts **

awk '/Up/ {print $2}' ping-sweep.gnmap > live-hosts.txt 

**# Find what services running on live hosts **

nmap -iL live-hosts.txt -oA service-scan -v10 --stats-every 1m -sV 
