## Minimum requirements
Minimum requirements for your PHP installation are as follows:
> PHP >= 7.3

# Introduction #

Enable mod_rewrite for Apache 2.4 (read [How to enable mod_rewrite for Apache 2.2](http://stackoverflow.com/questions/869092/how-to-enable-mod-rewrite-for-apache-2-4), [Enabling mod_rewrite on Windows Apache for URL rewriting](https://webdevdoor.com/php/mod_rewrite-windows-apache-url-rewriting).

## Website setup ##
Create directory /www/murreh/public

Apache http.conf should be:
```
<VirtualHost *:80>
...
DocumentRoot /www/murreh/public
ServerName murreh.local
...
CharsetDefault UTF-8
CharsetSourceEnc UTF-8
<Directory /www/murreh/public>
        AllowOverride all
        Options Indexes Includes FollowSymLinks MultiViews
        Require all granted
        php_admin_value open_basedir /www/murreh/:/var/tmp/
</Directory>
</VirtualHost>
```
# MySQL #
```
CREATE DATABASE murreh;

CREATE USER 'murreh'@'localhost' IDENTIFIED BY 'secret';
GRANT ALL ON `murreh`.* TO 'murreh'@'localhost';
FLUSH PRIVILEGES;
```
## GitHub

Clone the git repository to the created 'murreh-git' folder:
```
$ git clone https://github.com/lunata/murreh.git murreh-git
```

Copy all files from Git to the new murreh folder:
```
$ cp -a murreh-git/. murreh/
```

Remove the folder `murreh-git`:
```
rm -rf murreh-git
```

Download dependencies:
```
composer update
```
## Environment variables
Rename the .env.example file to .env

Type passwords in the .env file: 
```
DB_DATABASE=murreh
DB_USERNAME=murreh
DB_PASSWORD=secret
```
Fill variables MAIL_*

## Laravel framework file permission

See [Laravel framework file permission - Security](https://laracasts.com/discuss/channels/general-discussion/laravel-framework-file-permission-security)

```
sudo chgrp -R www-data storage bootstrap/cache
sudo chmod -R ug+rwx storage bootstrap/cache
```

## Laravel keys

```
php artisan key:generate
```

## DB migration
```
php artisan migrate
```
