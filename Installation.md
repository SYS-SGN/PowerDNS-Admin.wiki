# Installation (Ubuntu 20.04)

## Install and Configure MariaDB Server

Before starting, you will need to install the MariaDB database server in your system. By default, the latest version of MariaDB is not available in the Ubuntu 20.04 default repository. So you will need to add the MariaDB repository to your system.

First, install the required packages with the following command:

```console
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
GRANT ALL PRIVILEGES ON pdns.* TO 'pdns'@'localhost' WITH GRANT OPTION;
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

```ini
# MySQL Configuration
#
# Launch gmysql backend
launch+=gmysql

# gmysql parameters
gmysql-host=127.0.0.1
gmysql-port=3306
gmysql-dbname=pdns
gmysql-user=pdns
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
![Run PDNS server](https://github.com/atom-tr/PowerDNS-Admin/blob/c979de4f2d8194636cfda11428ddf5debcd4d5ab/docs/img/termtosvg_xs_ub687.svg)

Next, start the PowerDNS server with the following command:

```sh
systemctl start pdns
```

At this point, PowerDNS is started and listening on port 53. You can check it with the following command:

```sh
ss -alnp4 | grep pdns
```

You should get the following output:
![grep pdns](https://github.com/atom-tr/PowerDNS-Admin/blob/c979de4f2d8194636cfda11428ddf5debcd4d5ab/docs/img/termtosvg_e0i83083.svg)

## Install PowerDNS Admin

In this section, we will show you how to install PowerDNS admin with Nginx.

### Install Required Dependencies

First, install all the dependencies required for PowerDNS admin with the following command:

```sh
apt-get install nginx python3-dev libsasl2-dev libldap2-dev libssl-dev libxml2-dev libxslt1-dev libxmlsec1-dev libffi-dev pkg-config apt-transport-https virtualenv build-essential libmariadb-dev git python3-flask -y
```

Once all the dependencies are installed, add the Node.js repository with the following command:

```sh
curl -sL https://deb.nodesource.com/setup_14.x | bash -
```

Next, install the Node.js with the following command:

```sh
apt-get install nodejs -y
```

Next, add the yarn repository with the following command:

```sh
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | tee /etc/apt/sources.list.d/yarn.list
```

Next, update the repository and install Yarn with the following command:

```sh
apt-get update -y
apt-get install yarn -y
```

At this point, all the required dependencies are installed, you can now proceed to the next step.

### Download PowerDNS Admin

Next, download the latest version of PowerDNS admin from the Git repository to the Nginx root directory:

```git
git clone https://github.com/atom-tr/PowerDNS-Admin.git /opt/PowerDNS-Admin
```

Next, change the directory to the downloaded directory and create a Python virtual environment with the following command:

```sh
cd /opt/PowerDNS-Admin
virtualenv -p python3 venv
```

Next, activate the virtual environment and install all Python dependencies with the following command:

```sh
source ./venv/bin/activate
pip install -r requirements.txt
```

Next, deactivate from the Virtual environment with the following command:

```sh
deactivate
```

### Define Database Connection

> Create another database for PowerDNS Admin. It will help `flask db migrate` not effect to PowerDNS service

Create PowerDNS Admin user:

```sql
CREATE DATABASE pdnsadmin;
CREATE USER 'pdnsadmin'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON pdnsadmin.* TO 'pdnsadmin'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```

Next, you will need to define the PowerDNS database connection details to the `configs/production.py` file:

```sh
cp /opt/PowerDNS-Admin/configs/development.py /opt/PowerDNS-Admin/configs/production.py
vim /opt/PowerDNS-Admin/configs/production.py
export FLASK_CONF=../configs/production.py
echo "export FLASK_CONF=../configs/production.py" >> ./venv/bin/activate
```

Change the following lines:

```ini
SALT = 'yoursecretekey'
SECRET_KEY = 'yoursecretekey'
BIND_ADDRESS = '0.0.0.0'
PORT = 9191
HSTS_ENABLED = False
OFFLINE_MODE = False

SQLA_DB_USER = 'pdnsadmin'
SQLA_DB_PASSWORD = 'password'
SQLA_DB_HOST = '127.0.0.1'
SQLA_DB_NAME = 'pdnsadmin'
SQLALCHEMY_TRACK_MODIFICATIONS = True
```

Save and close the file then change the directory to the pdns and activate the virtual environment:

```sh
cd /opt/PowerDNS-Admin
echo "export FLASK_APP=powerdnsadmin/__init__.py" >> ./venv/bin/activate
source ./venv/bin/activate
```

Next, update the database with the following command:

```sh
flask db stamp head
flask db migrate
flask db upgrade
yarn install --pure-lockfile
flask assets build
```

Next, deactivate the virtual environment with the following command:

```sh
deactivate
```

### Enable PowerDNS Admin API

PowerDNS admin uses JSON API for reading statistics and modifying zone content, metadata and DNSSEC key material. You can enable it by editing the file pdns.conf:

```sh
vim /etc/powerdns/pdns.conf
```

Change the following lines:

```ini
api=yes
api-key=yoursecretekey
```

Save and close the file then restart the PowerDNS service to apply the changes:

```sh
systemctl restart pdns
```

## Configure Nginx for PowerDNS Admin

Next, you will need to configure the Nginx for PowerDNS admin. To do so, create an Nginx virtual host configuration file with the following command:

```sh
vim /etc/nginx/conf.d/pdns-admin.conf
```

Add the following lines:

```nginx
server {
  listen	*:80;
  server_name               pdnsadmin.example.com;

  index                     index.html index.htm index.php;
  root                      /opt/PowerDNS-Admin;
  access_log                /var/log/nginx/pdnsadmin_access.log combined;
  error_log                 /var/log/nginx/pdnsadmin_error.log;

  client_max_body_size              10m;
  client_body_buffer_size           128k;
  proxy_redirect                    off;
  proxy_connect_timeout             90;
  proxy_send_timeout                90;
  proxy_read_timeout                90;
  proxy_buffers                     32 4k;
  proxy_buffer_size                 8k;
  proxy_set_header                  Host $host;
  proxy_set_header                  X-Real-IP $remote_addr;
  proxy_set_header                  X-Forwarded-For $proxy_add_x_forwarded_for;
  proxy_headers_hash_bucket_size    64;

  location ~ ^/static/  {
    include  /etc/nginx/mime.types;
    root /opt/PowerDNS-Admin/powerdnsadmin;

    location ~*  \.(jpg|jpeg|png|gif)$ {
      expires 365d;
    }

    location ~* ^.+.(css|js)$ {
      expires 7d;
    }
  }

  location / {
    proxy_pass            http://unix:/run/pdnsadmin/socket;
    proxy_read_timeout    120;
    proxy_connect_timeout 120;
    proxy_redirect        off;
  }

}
```

Save and close the file then check the Nginx for any syntax error with the following command:

```sh
nginx -t
```

You should get the following output:

> nginx: the configuration file /etc/nginx/nginx.conf syntax is ok<br>
> nginx: configuration file /etc/nginx/nginx.conf test is successful

Next, change the ownership of the pdns to www-data:

```sh
chown -R www-data:www-data /opt/PowerDNS-Admin
```

Finally, restart the Nginx service to apply the changes:

```sh
systemctl restart nginx
```

## Create a Systemd Service File for PowerDNS Admin

Next, you will need to create a systemd service file to manage the PowerDNS service.
First, create a pdns service file with the following command:

```sh
vim /etc/systemd/system/pdnsadmin.service
```

Add the following lines:

```ini
[Unit]
Description=PowerDNS-Admin
Requires=pdnsadmin.socket
After=network.target

[Service]
PIDFile=/run/pdnsadmin/pid
User=pdns
Group=pdns
WorkingDirectory=/opt/PowerDNS-Admin
ExecStart=/opt/PowerDNS-Admin/venv/bin/gunicorn --pid /run/pdnsadmin/pid --bind unix:/run/pdnsadmin/socket 'powerdnsadmin:create_app()'
ExecReload=/bin/kill -s HUP $MAINPID
ExecStop=/bin/kill -s TERM $MAINPID
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

Save and close the file then create a pdnsadmin sockt file with the following command:

```sh
vim /etc/systemd/system/pdnsadmin.socket
```

Add the following lines:

```ini
[Unit]
Description=PowerDNS-Admin socket

[Socket]
ListenStream=/run/pdnsadmin/socket

[Install]
WantedBy=sockets.target
```

Save and close the file then create required files and directories with the following command:

```sh
echo "d /run/pdnsadmin 0755 pdns pdns -" >> /etc/tmpfiles.d/pdnsadmin.conf
mkdir /run/pdnsadmin/
chown -R pdns: /run/pdnsadmin/
chown -R pdns: /opt/PowerDNS-Admin/powerdnsadmin/
```

Add database config for PDNSAdmin service

```sh
sudo systemctl edit pdnsadmin.service
```

add more `Environment` line

```sh
[Service]
Environment="FLASK_CONF=../configs/production.py"
```

Next, reload the systemd daemon with the following command:

```sh
systemctl daemon-reload
```

Next, enable the pdnsadmin service to start at system reboot with the following command:

```sh
systemctl enable --now pdnsadmin.service pdnsadmin.socket
```

Next, verify the status of both service using the following command:

```sh
systemctl status pdnsadmin.service pdnsadmin.socket
```

You should get the following output:

## Add URL Redirect record type



# Access PowerDNS Admin Web UI

Now, open your web browser and access the PowerDNS admin web interface using the URL http://pdnsadmin.example.com. You will be redirected to the following page:

![Login](https://www.howtoforge.com/images/how_to_install_powerdns_admin_on_ubuntu_2004/p1.png)

Click on the Create an account button. You should see the following screen:

![](https://www.howtoforge.com/images/how_to_install_powerdns_admin_on_ubuntu_2004/p2.png?ezimgfmt=rs:942x650/rscb5/ng:webp/ngcb5)

Provide your admin user details and click on the Register button to create an account. You should see the PowerDNS admin login page in the following screen:

![](https://www.howtoforge.com/images/how_to_install_powerdns_admin_on_ubuntu_2004/p3.png?ezimgfmt=rs:942x591/rscb5/ng:webp/ngcb5)

Provide your admin username, password and click on the Sign In button. You should see the PowerDNS admin web interface in the following page:

![](https://www.howtoforge.com/images/how_to_install_powerdns_admin_on_ubuntu_2004/p6.png?ezimgfmt=rs:942x629/rscb5/ng:webp/ngcb5)

Here, provide the PowerDNS API URL to connect to PowerDNS and manage it. Then, click on the Update button to save the changes. You should see the following page:

![](https://github.com/atom-tr/PowerDNS-Admin/blob/ca20bc5874488f96dfa785a7b596284ab35e515f/docs/img/api_setting.jpeg)

Click on the Dashboard button. You should see the PowerDNS admin dashboard in the following screen:

![](https://www.howtoforge.com/images/how_to_install_powerdns_admin_on_ubuntu_2004/p8.png?ezimgfmt=rs:942x629/rscb5/ng:webp/ngcb5)
