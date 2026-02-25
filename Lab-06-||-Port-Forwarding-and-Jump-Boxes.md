sudo hostnamectl set-hostname new-hostname


sudo adduser username
sudo usermod -aG sudo username



sudo nano /etc/netplan/00-installer-config.yaml

network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:                          # your interface name
      dhcp4: false
      addresses:
        - 192.168.1.100/24          # your static IP + subnet
      routes:
        - to: default
          via: 192.168.1.1          # your gateway
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4

sudo netplan apply