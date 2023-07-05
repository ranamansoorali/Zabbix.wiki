Zabbix proxy is a service that can collect performance and availability data from the end devices on behalf of the Zabbix server. You can use a Zabbix proxy to monitor remote locations behind the firewall or locations that have unreliable communication and to offload the Zabbix server in large environments.

![image](https://github.com/ranamansoorali/Zabbix/assets/50435115/11993109-a1f4-499d-9fd2-99d60e269cdc)

# Installing Zabbix proxy

Before you install proxy, keep in mind that your proxy version must match the Zabbix server version!
You can check Zabbix server version with the command 

`zabbix_server -V`

To install Zabbix proxy you need to visit download page of the Zabbix official website. Chose your OS and it's version and the DB that you're using on your machine. 

![image](https://github.com/ranamansoorali/Zabbix/assets/50435115/24e7c63c-49f6-4224-a1e5-e1b36c924eaf)

# a. Install Zabbix repository

Disable Zabbix packages provided by EPEL, if you have it installed. Edit file /etc/yum.repos.d/epel.repo and add the following statement.

`[epel]`

`...`

`excludepkgs=zabbix*`

### Proceed with installing zabbix repository.

`rpm -Uvh https://repo.zabbix.com/zabbix/6.4/rhel/9/x86_64/zabbix-release-6.4-1.el9.noarch.rpm`

`dnf clean all`

# b. Install Zabbix proxy

`dnf install zabbix-proxy-mysql zabbix-sql-scripts zabbix-selinux-policy`

# c. Create initial database

Make sure you have database server up and running.

Run the following on your database host.

`mysql -uroot -p`

`password`

`mysql> create database zabbix_proxy character set utf8mb4 collate utf8mb4_bin;`

`mysql> create user zabbix@localhost identified by 'password';`

`mysql> grant all privileges on zabbix_proxy.* to zabbix@localhost;`

`mysql> set global log_bin_trust_function_creators = 1;`

`mysql> quit;`

On Zabbix server host import initial schema and data. You will be prompted to enter your newly created password.

`cat /usr/share/zabbix-sql-scripts/mysql/proxy.sql | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix_proxy`

Disable log_bin_trust_function_creators option after importing database schema.

`mysql -uroot -p`
`password`
`mysql> set global log_bin_trust_function_creators = 0;`
`mysql> quit;`

# d. Configure the database for Zabbix proxy
Edit file /etc/zabbix/zabbix_proxy.conf

`DBPassword=password`

# e. Start Zabbix proxy process

Start Zabbix proxy process and make it start at system boot.

` systemctl restart zabbix-proxy`

 `systemctl enable zabbix-proxy`

