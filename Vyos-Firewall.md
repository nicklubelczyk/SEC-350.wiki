## How to save changes in Vyos
* configure #Brings you into editing mode
* commit #Commits the change
* save #Saves it
* exit #Leaves editing mode

## How to setup up Vyos firewall
### Set the Hostname
configure

set system host-name fw1-yourname

commit

save
### Remove DHCP
configure

delete interfaces ethernet eth0 address dhcp

delete interfaces ethernet eth1 address dhcp

delete interfaces ethernet eth2 address dhcp

commit

save
### Add interfaces
### WAN interface
configure

set interfaces ethernet eth0 address IP ADDRESS/24

set interfaces ethernet eth0 description "SEC350 WAN"

commit

save
### DMZ Interface
configure

set interfaces ethernet eth1 address IP ADDRESS/29

set interfaces ethernet eth1 description "DMZ"

commit

save
### LAN Interface
configure

set interfaces ethernet eth2 address IP ADDRESS/24

set interfaces ethernet eth2 description "LAN"

commit

save
### Set Default Route
configure

set protocols static route 0.0.0.0/0 next-hop WAN IP ADDRESS

commit

save
### Set DNS
configure

set system name-server WAN IP ADDRESS

commit

save
### Set NAT
configure

set nat source rule 10 description "NAT FROM DMZ to WAN"

set nat source rule 10 outbound-interface name eth0

set nat source rule 10 source address 172.16.50.0/29

set nat source rule 10 translation address masquerade

commit

save
### Set DNS Forwarding
configure

set service dns forwarding listen-address WAN IP Address

set service dns forwarding allow-from 172.16.50.0/29

commit

save
### Changing a Password on VyOS
		configure
		set system login user vyos authentication plaintext-password PASSWORD
		commit
		save
		exit
