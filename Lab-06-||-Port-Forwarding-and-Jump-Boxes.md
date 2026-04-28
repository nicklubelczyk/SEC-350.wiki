
## Ubuntu System Setup
### Setting New Hostname on Ubuntu
	sudo hostnamectl set-hostname new-hostname
### Add New Sudo User
	sudo adduser username
	sudo usermod -aG sudo username
### Network Settings using Netplan
Writing the config file to `sudo nano /etc/netplan/00-installer-config.yaml`
Write this in the file:

		network:
		  version: 2
		  renderer: networkd
		  
                  ethernets:
		    ens18:
	              dhcp4: false
	              addresses:
	                - 192.168.1.100/24
	              routes:
	                 - to: default
	                   via: 192.168.1.1
	              nameservers:
	                addresses: [8.8.8.8, 1.1.1.1]

Then apply changes with `sudo netplan apply`