# Overview
This application stores all its information in a MySQL database.  So you need to set it up.  Below are steps to  setup server and also if for some reason you need to delete MySQL.
## Linux
### Install
* sudo apt install mysql-server-core-5.7
* sudo apt install mysql-client-core-5.7
* sudo apt install mysql-server
* sudo systemctl status mysql - Checks to see if server is running
* sudo mysql_secure_installation
* * Will ask you if you want a password plugin.  I just hit return for no
* * Answer all other questions y or Y
* sudo mysql - This will connect to mysql
* Link to how to install https://linuxize.com/post/how-to-install-mysql-on-ubuntu-18-04/
### Uninstall
* sudo apt-get remove --purge mysql-server mysql-client mysql-common -y
* sudo apt-get autoremove -y
* sudo apt-get autoclean
* rm -rf /etc/mysql
* sudo find / -iname 'mysql*' -exec rm -rf {} \;
* link to uninstall - https://help.cloud66.com/node/how-to-guides/databases/shells/uninstall-mysql.html
## Useful Commands
* Connect to server mysql -u root -p 
* Show all databases - show databases;
* Change to a database - use stockmarketgame;
* See tables in database - show tables;
* Create new Database - create database stockmarketgame;
* Add User - GRANT ALL PRIVILEGES ON *.* TO 'gdaxuser'@'localhost' IDENTIFIED BY 'test123';
* * gdaxuser - Is the user.  Just replace it to what you want it to be.
* * test123 - Is the password.  Make sure to give it a good password  

## MySql Workbench
* Linux
* * Command to start application - /usr/bin/mysql-workbench  
* Connect to database - use stockmarketgame;
