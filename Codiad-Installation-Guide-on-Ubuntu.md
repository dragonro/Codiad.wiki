##Quick install on Ubuntu

### HTTPD + PHP setup

    sudo apt-get install apache2
    sudo apt-get install php

    sudo service apache2 restart
    
### GIT setup

    sudo apt-get install git

### Install Codiad

Note: On Ubuntu 13.04 or below the default path is ```/var/www/```

    sudo rm -rfv /var/www/html/*
    sudo mkdir /var/www/html/ide/
    sudo git clone https://github.com/dragonro/Codiad /var/www/html/ide/
    sudo touch /var/www/html/ide/config.php
    sudo chown www-data:www-data -R /var/www/html/ide/

```rm -rf``` will delete any folder, subfolder and file that you put after it, so if you put ```rm -rf /``` or ```rm -rf *``` it will delete all files on your system ( or at least all of them you have permission to delete ), so be very careful with this command.

Open your installation with http://your-ip-adress/ and finish the installation. 