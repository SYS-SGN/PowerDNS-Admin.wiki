# Installation (Ubuntu 20.04)

## Install and Configure MariaDB Server

Before starting, you will need to install the MariaDB database server in your system. By default, the latest version of MariaDB is not available in the Ubuntu 20.04 default repository. So you will need to add the MariaDB repository to your system.

First, install the required packages with the following command:

```sh
apt-get install software-properties-common gnupg2 -y
```

Once all the packages are installed, add the MariaDB signing key with the following command:

```sh
apt-key adv --fetch-keys 'https://mariadb.org/mariadb_release_signing_key.asc'
```

Next, add the MariaDB repository with the following command:

```sh
add-apt-repository 'deb [arch=amd64,arm64,ppc64el] http://mirrors.ukfast.co.uk/sites/mariadb/repo/10.5/ubuntu focal main'
```

Next, install the MariaDB server by running the following command:

```sh
apt-get install mariadb-server -y
```

Once installed, you will need to create a database and user for PowerDNS (not PowerDNS Admin).

```sh
mysql
```

Once login, create a database and user with the following command:

```sql
CREATE DATABASE pdns;
CREATE USER 'pdns'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON pdns.* TO 'pnds'@'localhost' WITH GRANT OPTION;
```

Next, flush the privileges and exit from the MariaDB shell with the following command:

```sql
FLUSH PRIVILEGES;
EXIT;
```

## Install PowerDNS

First, you will need to disable the systemd-resolved service from your system. You can disable it with the following command:

```sh
systemctl disable --now systemd-resolved
```

Next, remove the default resolv.conf file and create a new file:

```sh
rm -rf /etc/resolv.conf
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```

Next, install the PowerDNS server with the following command:

```sh
apt-get install pdns-server pdns-backend-mysql -y
```

Once the PowerDNS is installed, you can proceed to the next step.

## Configure PowerDNS

First, you will need to import the PowerDNS database schema to the PowerDNS database. You can import it with the following command:

```sh
mysql -u pdns -p pdns < /usr/share/pdns-backend-mysql/schema/schema.mysql.sql
```

Next, you will need to define the PowerDNS database connection details. You can do it by editing the file pdns.local.gmysql.conf:

```sh
vim /etc/powerdns/pdns.d/pdns.local.gmysql.conf
```

Change the following lines:

```sh
# MySQL Configuration
#
# Launch gmysql backend
launch+=gmysql

# gmysql parameters
gmysql-host=127.0.0.1
gmysql-port=3306
gmysql-dbname=pdns
gmysql-user=pdnsadmin
gmysql-password=password
gmysql-dnssec=yes
# gmysql-socket=
```

Save and close the file then give proper permission to the file pdns.local.gmysql.conf:

```sh
chmod 640 /etc/powerdns/pdns.d/pdns.local.gmysql.conf
```

Next, stop the PowerDNS server and verify the PowerDNS with the following command:

```sh
systemctl stop pdns
pdns_server --daemon=no --guardian=no --loglevel=9
```

If everything is fine, you should get the following output:
![Run PDNS server](https://github.com/atom-tr/PowerDNS-Admin/blob/e1634a9805fa6b2b2a5bd4dd854b31564996e663/docs/img/termtosvg_xs_ub687.svg)