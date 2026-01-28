## Overview
This page is about the features we added to our network during the Week 2 lab. The info in these sections have been added to their respectable sections of this wiki, but here is an overview of key things we contributed.
## Changing a Password on VyOS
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
This goes on the machine that you want to get logs of.

 1. Create the rsyslog config

		sudo nano /etc/rsyslog.d/sec350.conf
2. Add this forwarding rule to it
		
		authpriv.* @172.16.50.5
3. Don't forget to restart rsyslog

		sudo systemctl restart rsyslog

## How to Add a Drop In File Config
1. Recomment the basic UDP and TCP reception found in `sudo nano /etc/rsyslog.conf`

		# Provides UDP syslog reception
		#module(load="imudp")
		#input(type="imudp" port="514")

		# Provides TCP syslog reception
		#module(load="imtcp")
		#input(type="imtcp" port="514")
2. Download our configuration
		
		cd /etc/rsyslog.d
		sudo wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
3. Don't forget to restart rsyslog
	
			sudo systemctl restart rsyslog
> In order to forward events from clients to this server pc, like authentication logs, check the section about about Authpriv!
## How To Foward Auth Events From VyOS

		configure
		set system syslog remote 172.16.50.5 facility authpriv level infocommit
		save
## Troubleshooting

 - Configure your network interface in hardware before you start setting up the machine, why did I forget that!
 - Do **NOT** put the configuration of logging auth events on the log machine itself, it will create a logging loop that will flood your logs and fill up your drive space. It goes on a remote pc!
 - Think something's not working? Remember to restart the service!
 - If you aren't able to get logs, your firewall might be blocking it. Add the port 514 to your firewall, look back to week 1 for instructions on how to do that!
 - Be sure you set the correct  username and hostname for the SSH key, it has to match the machine!