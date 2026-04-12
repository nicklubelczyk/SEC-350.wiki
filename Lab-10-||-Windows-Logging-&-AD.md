### Port Group:

	set firewall group port-group AD-ports port 53
	set firewall group port-group AD-ports port 88
	set firewall group port-group AD-ports port 135
	set firewall group port-group AD-ports port 389
	set firewall group port-group AD-ports port 445
	set firewall group port-group AD-ports port 464
	set firewall group port-group AD-ports port 636
	set firewall group port-group AD-ports port 3268
	set firewall group port-group AD-ports port 3269
	set firewall group port-group AD-ports port 49152-65535
### LAN-to-MGMT Rules:

	set firewall ipv4 name LAN-to-MGMT rule 50 action accept
	set firewall ipv4 name LAN-to-MGMT rule 50 description "AD TCP"
	set firewall ipv4 name LAN-to-MGMT rule 50 destination address 172.16.200.11
	set firewall ipv4 name LAN-to-MGMT rule 50 destination group port-group AD-ports
	set firewall ipv4 name LAN-to-MGMT rule 50 protocol tcp
	set firewall ipv4 name LAN-to-MGMT rule 50 source address 172.16.150.0
	
	set firewall ipv4 name LAN-to-MGMT rule 60 action accept
	set firewall ipv4 name LAN-to-MGMT rule 60 description "AD UDP"
	set firewall ipv4 name LAN-to-MGMT rule 60 destination address 172.16.200.11
	set firewall ipv4 name LAN-to-MGMT rule 60 destination group port-group AD-ports
	set firewall ipv4 name LAN-to-MGMT rule 60 protocol udp
	set firewall ipv4 name LAN-to-MGMT rule 60 source address 172.16.150.0
	set firewall ipv4 name LAN-to-MGMT rule 60 action accept
### Temporary Allow-All Firewall Rule for Install:
This allows for internet connection to download the file from the internet. This fully exposes your network, so make sure to delete it after your done!

	set firewall ipv4 name MGMT-to-LAN rule 99 action 'accept'
	set firewall ipv4 name MGMT-to-LAN rule 99 description 'temp'
	set firewall ipv4 name MGMT-to-LAN rule 99 protocol 'all'
Do this after you install:

	delete firewall ipv4 name MGMT-to-LAN rule 99