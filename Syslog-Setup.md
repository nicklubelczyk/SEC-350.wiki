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