### Changing a Password on VyOS
		configure
		set system login user vyos authentication plaintext-password PASSWORD
		commit
		save
		exit
## SSH Using Key-Based Auth
### Generate a SSH Key
Usually done on the machine you are planning to connect to stuff with

		ssh-keygen -t ed25519 -C "USERNAME@HOSTNAME"

> Send to default location `/home/USERNAME/.ssh/id_ed25519`
### Copy the Key to Systems
These are machines you are planning to connect to from the previous machine
		
		ssh-copy-id USERNAME@IP.ADDR
## How to Log Authpriv Messages on Linux
### Client System
This is the machine that you want sto get logs of

 1. Create the rsyslog config

		sudo nano /etc/rsyslog.d/sec350.conf
2. Add this forwarding rule to it
		
		authpriv.* @172.16.50.5
3. Don't forget to restart rsyslog

		sudo systemctl restart rsyslog