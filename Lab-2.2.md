Nmap scan against RDP TCP port: 
`sudo nmap 10.0.17.X -p 3389`

Install remmina (for RDP):
```
sudo apt-get update
sudo apt-get install remmina
```
Add -sV (Service Version) flag to nmap:
`sudo nmap -sV 10.0.17.X -p 3389`

Use -A for more info:
`sudo nmap -A 10.0.17.X -p 3389`

Run nmap against Win10 system only targeting TCP ports 1-6000:
`sudo nmap 10.0.17.X -p 1-6000`

Version scan only against exposed ports:
`sudo nmap 10.0.17.X -sV -p 135,139,445,3389`

Increase output using A:
`sudo nmap 10.0.17.X -A -p 135,139,445,3389`