# Useful linux commands for developers/admins
## Server resource monitoring
Memory, CPU, thread utilization
> htop

Free/used memory
> free -g

## Networks
Connectivity check
> ping

> telnet

Open ports on external server
> nmap

## Tracking
Location tracking of IP
> geoip

## Generating SSH Keys
> ssh-keygen -t rsa -b 4096 -C "reeno.lesigues@gmail.com"

## Disabling firewall
>systemctl stop firewalld.service
 
## Firewall Enabling
>systemctl start firewalld
iptables -L -v 
firewall-cmd --list-all | grep -i 5044
firewall-cmd --permanent --zone=public --add-rich-rule=' rule family="ipv4" source address="127.0.0.1" port protocol="tcp" port="5044" accept'
firewall-cmd --reload 
