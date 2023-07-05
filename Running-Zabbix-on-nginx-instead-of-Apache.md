# Running zabbix on nginx instead of Apache

You need to stop apache service using:

`systemctl stop httpd`

`systemctl disable httpd`

# Installing conf file for nginx

You need go to the zabbix site for downloads. 

 `https://www.zabbix.com/download?zabbix=6.4&os_distribution=centos&os_version=9&components=server_frontend_agent&db=mysql&ws=apache`

You'll see a package there named "zabbix-nginx-conf" . We need to install this package to run Zabbix on nginx. 

`dnf install zabbix-nginx-conf`

# Configure PHP for Zabbix frontend

Edit file /etc/nginx/conf.d/zabbix.conf uncomment and set 'listen' and 'server_name' directives.

# Start Zabbix server and agent processes

Start Zabbix server and agent processes

`systemctl restart zabbix-server zabbix-agent nginx php8.1-fpm`

` systemctl enable zabbix-server zabbix-agent nginx php8.1-fpm`



