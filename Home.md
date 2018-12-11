Welcome to the T3CH1LABS.github.io wiki!

**# NMAP Commands to save time **

**# Find Printers with NMAP **

nmap -O 172.16.127.0/24 -oG - | grep printer >> 127NetPrinter.csv 

**# Find LIVE Hosts **

nmap -sP -oA Branches/230Network 172.16.230.0/24 

**# Find all hosts in the network **

nmap -n -sn 172.16.124.0/24 -oA ping-sweep -v10 --stats-every 15s 

**# Extract live hosts **

awk '/Up/ {print $2}' ping-sweep.gnmap > live-hosts.txt 

**# Find what services running on live hosts **

nmap -iL live-hosts.txt -oA service-scan -v10 --stats-every 1m -sV 
