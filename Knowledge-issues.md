# Setting

## Failed in step `flask db upgrade`

### `Error: No such command "db".`

Check missing package by run 

```sh
flask --help
```

If it show `ModuleNotFoundError: No module named 'flask_seasurf'` but this package already installed. Run:

```sh
cat `which flask`
```

if it show something with `python2`. edit it to `python` or `python3`

### `ValueError: invalid interpolation syntax in 'mysql:...`

33

In the migrations/env.py file, you will find the code that is responsible for this issue.

```py
config.set_main_option('sqlalchemy.url',
                       current_app.config.get('SQLALCHEMY_DATABASE_URI'))
```

If there are % signs in the SQLALCHEMY_DATABASE_URI, this will cause an error.

You can solve this by editing the migrations/env.py file, and changing the offending line as follows

```py
db_url_escaped = current_app.config.get('SQLALCHEMY_DATABASE_URI').replace('%', '%%')`
config.set_main_option('sqlalchemy.url', db_url_escaped)
```

# Server Error

## 502 Bad gateway

After run `flask assets build` or some thing else make permission changed. run:

```sh
chown -R pdns: /var/www/html/pdns/powerdnsadmin/
```
