## Ubuntu / Debian Systems


## Rocky / CentOS Systems

 1. Edit the config file for rsyslog
 

	    sudo nano /etc/rsyslog.conf


 2. Comment out this line

		$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat`
 3. Should look like:
		
		#$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
## VyOS Systems