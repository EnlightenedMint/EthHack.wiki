Bash script for ping sweep:

```
#!/bin/bash

for ip in $(seq 2 50); do 
    ping -c 1 10.0.5.$ip | grep "64 bytes" | cut -d " " -f 4 | tr -d ";" &
done
```
./nameofscript.sh > nameoffile.format


Fping sweep:
```
sudo fping -g 10.0.5.2 10.0.5.50 -qa > textfilename.txt
```

nmap: nmap -sn scan of 10.0.5.2-50 and outputs the list of ip addresses to sweep.txt 
```
sudo nmap -n -sn --open 10.0.5.2-50 | grep 10.0.5 | cut -d " " -f 5 > sweep.txt
```
