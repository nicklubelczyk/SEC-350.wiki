## Consists of 2 servers:
* Web01 = Web server that sends logs
* Log01 = Log server that receives and stores logs

## Important Server Setup
### How to install rsyslog
sudo dnf install rsyslog

sudo systemctl enable rsyslog

sudo systemctl start rsyslog

sudo systemctl status rsyslog

### How to allow logs to be sent over tcp and udp
sudo nano /etc/rsyslog.conf
Uncomment and enable:
module(load="imudp")

input(type="imudp" port="514")

module(load="imtcp")

input(type="imtcp" port="514")

save & exit

### Configure Firewall
sudo firewall-cmd --permanent --add-port=514/udp

sudo firewall-cmd --permanent --add-port=514/tcp

sudo firewall-cmd --reload

sudo firewall-cmd --list-all


### Verify listening ports
sudo ss -tuln | grep 514

## Important Client Setup
### Install rsyslog
sudo dnf install rsyslog

sudo systemctl enable rsyslog

sudo systemctl start rsyslog

sudo systemctl status rsyslog
### Configure Client
sudo vi /etc/rsyslog.d/sec350.conf

user.notice @LOG SERVER IP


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
