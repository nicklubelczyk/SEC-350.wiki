## Updating VyOS
This strategy grabs the current lastest version of Vyos, adds it as a system image, then sets it as the new default boot. The benefit here is that the old image is still usuable as a backup if needed!

	add system image https://downloads.vyos.io/rolling/current/vyos-rolling-latest.iso
	# Follow the prompt to set the new image as default boot
	
	reboot
	show version

## RIP Routing
### Configure RIP:
RIP allows automatic routing of network traffic between routers.
		
		configure
		set protocols rip interface eth0
		set protocols rip interface eth1
		set protocols rip interface eth2
		set protocols rip network 172.16.0.0/16
		commit
		save
		exit
## Firewall Zones
Zones set interfaces that control traffic between zones.
### Create Zones:
	configure
	set firewall zone WAN
	set firewall zone LAN
	set firewall zone DMZ
	set firewall zone WAN member interface eth0
	set firewall zone LAN member interface eth1
	set firewall zone DMZ member interface eth2
	commit
	save

## Firewall Rules

### Create Firewall:
	configure
	set firewall ipv4 name WAN-to-DMZ default-action drop
	set firewall ipv4 name WAN-to-DMZ default-log

### Allow HTTP to web server:
	set firewall ipv4 name WAN-to-DMZ rule 10 action accept
	set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
	set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3
	set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80

### Assign firewall to zone:
	set firewall zone DMZ from WAN firewall name WAN-to-DMZ
	commit
	save
## Allow Traffic Back Through

### Default Drop Rule:
	configure
	set firewall ipv4 name DMZ-to-WAN default-action drop
	set firewall ipv4 name DMZ-to-WAN default-log
### Allow Returned Traffic:
	set firewall ipv4 name DMZ-to-WAN rule 1 action accept
	set firewall ipv4 name DMZ-to-WAN rule 1 protocol all
	set firewall ipv4 name DMZ-to-WAN rule 1 state established
	set firewall ipv4 name DMZ-to-WAN rule 1 state related
### Assign to zone:
	set firewall zone WAN from DMZ firewall name DMZ-to-WAN
	commit
	save
## Firewall Rule Templates
### Allow a Service:
	set firewall ipv4 name NAME rule XX action accept
	set firewall ipv4 name NAME rule XX protocol tcp
	set firewall ipv4 name NAME rule XX destination address DEST-IP
	set firewall ipv4 name NAME rule XX destination port PORT

### Allow from a Specific Host:
	set firewall ipv4 name NAME rule XX action accept
	set firewall ipv4 name NAME rule XX protocol tcp
	set firewall ipv4 name NAME rule XX source address SOURCE-IP
	set firewall ipv4 name[NAME rule XX destination port PORT

### Allow Return Traffic:
	set firewall ipv4 name [NAME] rule 1 action accept
	set firewall ipv4 name [NAME] rule 1 protocol all
	set firewall ipv4 name [NAME] rule 1 state established
	set firewall ipv4 name [NAME] rule 1 state related
## Debugging Firewall Blocks
Here are some ideas where to start to identify a problem if your firewall is blocking connections!

- First make sure you can access your default gateway and ping inside your network!
 -  Monitor firewall logs - `tail -f /var/log/messages`
 - Check firewall zones - `show firewall zone`
 - Check firewall rules - `show firewall ipv4 name NAME`
## Exporting VyOS Firewall Rules
For these labs, I've been using the amazing tool termbin! All you have to do is output the configuration to a .txt file, then connect to termbin.com using netcat and it will give you a super short URL that you can just type into your main machine for easy copy and paste!
 
	show configuration commands |  grep -v "syslog global\|ntp\|login\|console\|hw-id\|loopback\|conntrack"  > /tmp/fw-config.txt
	
	cat /tmp/fw-config.txt |  nc termbin.com 9999