## Installing Nginx
1. Install on the server pc:
		
		sudo apt update
		sudo apt install nginx -y
		sudo systemctl start nginx
		sudo systemctl enable nginx
2. Create Test page:

		sudo  nano /var/www/html/index.html
		
		
		<html>
		<body>
		<p>Test Page</p>
		</body>
		</html>
## Installing DHCP Server
1. Install the DHCP server package
		
		sudo  apt update
		sudo  apt  install isc-dhcp-server -y
2. Set the interface to use

		sudo  nano /etc/default/isc-dhcp-server
		

		INTERFACESv4="eth0"
3. Configure settings in `sudo nano /etc/dhcp/dhcpd.conf`
		
		# Global settings
		default-lease-time 600;
		max-lease-time 7200;
		authoritative;
		
		# Subnet declaration
		subnet 192.168.1.0 netmask 255.255.255.0 {
		 range 192.168.1.100 192.168.1.200;
		 option routers 192.168.1.1;
		  option subnet-mask 255.255.255.0;
		  option domain-name-servers 8.8.8.8, 8.8.4.4;
		}
4. Start and enable the service:
	
		sudo systemctl start isc-dhcp-server
		sudo systemctl enable isc-dhcp-server
## Passwordless SSH from Windows to Server
1. Generate the keypair on the windows client using Powershell:
		
		ssh-keygen -t ed25519 -C "your-label"
2. Copy the key over to the Ubuntu server:
		
		type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh username@192.168.1.x "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
3. On the Ubuntu server, change these permissions:
		
		chmod 700 ~/.ssh
		chmod 600 ~/.ssh/authorized_keys