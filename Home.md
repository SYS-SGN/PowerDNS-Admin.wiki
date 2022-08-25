Check out all of documents of PDNS Admin [https://github.com/PowerDNS-Admin/PowerDNS-Admin/wiki](https://github.com/PowerDNS-Admin/PowerDNS-Admin/wiki)

Update this repo by: https://medium.com/@john_pels/sync-your-git-fork-to-the-original-repo-a57d5084e20e

## Edit css/js on custom

After edit there files run build assets

```sh
source flask/bin/activate
yarn install --pure-lockfile
flask assets build
chown -R pdns: /var/www/html/pdns/powerdnsadmin/
deactivate
```