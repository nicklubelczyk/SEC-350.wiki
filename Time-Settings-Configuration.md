## Linux (Ubuntu/Rocky) Default Time Scheme
The default scheme for the date/time in rsyslog on both Ubuntu and Rocky linux is
`MON DAY HH:MM:SS`. Importantly, this scheme does not include year and timezone.
## How to Enable High-Precision Timestamps
High Precision Timestamps attach more information pertaining to the date and time of an event when it is logged. Without this, the logs may not include years, timezone, or milliseconds in the timestamps. Enabling this is extremely helpful for sysadmin!
### Ubuntu / Debian Systems
 1. Edit the config file for rsyslog
 

	    sudo nano /etc/rsyslog.conf
 2. Comment out this line

		$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat`
 3. Should look like:
		
		#$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
4. Don't forget to restart rsyslog
		
		sudo systemctl restart rsyslog
### Rocky / CentOS Systems
 1. Edit the config file for rsyslog
 

	    sudo nano /etc/rsyslog.conf


 2. Comment out this line

		$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
 3. Should look like:
		
		#$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
4. Don't forget to restart rsyslog
		
		sudo systemctl restart rsyslog