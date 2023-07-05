Zabbix is an open-source network monitoring and management software that provides a centralized platform for monitoring the performance and availability of network resources, servers, applications, and services. It offers a wide range of features including monitoring, alerting, visualization, performance and capacity planning, fault management, and distributed monitoring.

# Zabbix Installation
To install Zabbix, one need to choose the integrations related to it. To start with, use the following link:

`https://www.zabbix.com/download`

You can choose your OS and its version from there and it'll provide you the detailed step to install it on your machine. _Zabbix slack alerts only work with the latest zabbix version and that is not supported with CentOS7 for that purposes you need to upgrade your OS I've used Centos 9._

![image](https://github.com/ranamansoorali/Zabbix/assets/50435115/977b8717-be97-4489-8b4c-b6e468825000)


## a. Install Zabbix repository
Disable Zabbix packages provided by EPEL, if you have it installed. Edit file /etc/yum.repos.d/epel.repo and add the following statement.

`[epel]`

`...`

`excludepkgs=zabbix*`

Proceed with installing zabbix repository.

`rpm -Uvh https://repo.zabbix.com/zabbix/6.4/rhel/9/x86_64/zabbix-release-6.4-1.el9.noarch.rpm`

`dnf clean all`

## b. Install Zabbix server, frontend, agent

 `dnf install zabbix-server-mysql zabbix-web-mysql zabbix-apache-conf zabbix-sql-scripts zabbix-selinux-policy zabbix-agent`

## c. Create initial database

Make sure you have database server up and running.

Run the following on your database host.

`mysql -uroot -p`

`password`

`mysql> create database zabbix character set utf8mb4 collate utf8mb4_bin;`

`mysql> create user zabbix@localhost identified by 'password';`

`mysql> grant all privileges on zabbix.* to zabbix@localhost;`

`mysql> set global log_bin_trust_function_creators = 1;`

`mysql> quit;`

On Zabbix server host import initial schema and data. You will be prompted to enter your newly created password.

`zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix`

Disable log_bin_trust_function_creators option after importing database schema.

`mysql -uroot -p`

`password`

`mysql> set global log_bin_trust_function_creators = 0;`

`mysql> quit;`

## d. Configure the database for Zabbix server

Edit file /etc/zabbix/zabbix_server.conf

`DBPassword=password`

## e. Start Zabbix server and agent processes

Start Zabbix server and agent processes and make it start at system boot.

`systemctl restart zabbix-server zabbix-agent httpd php-fpm`

`systemctl enable zabbix-server zabbix-agent httpd php-fpm`

## f. Open Zabbix UI web page
The default URL for Zabbix UI when using Apache web server is http://your_ip/zabbix

Make sure to stop firewalld or allow 80 port. 


