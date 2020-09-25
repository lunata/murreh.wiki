## Minimum requirements
Minimum requirements for your PHP installation are as follows:
> PHP >= 7.3

# Introduction #

Let's setup LAMP and laravel. 

Enable mod_rewrite for Apache 2.4 (read [How to enable mod_rewrite for Apache 2.2](http://stackoverflow.com/questions/869092/how-to-enable-mod-rewrite-for-apache-2-4), [Enabling mod_rewrite on Windows Apache for URL rewriting](https://webdevdoor.com/php/mod_rewrite-windows-apache-url-rewriting).

## Windows ##
Read [How To easy install Apache 2.4 and PHP 7 on Windows](http://www.awesomeprojects.xyz/2016/05/how-to-manually-install-apache-24-and.html).

[Installing Apache 2.4 and PHP 7 for Development on Windows](https://danielarancibia.wordpress.com/2015/09/27/installing-apache-2-4-and-php-7-for-development-on-windows/).

Apache http.conf should be:
```
DocumentRoot "E:/all/projects/git/dialect-karel"
<Directory "E:/all/projects/git/dialect-karel">
...
</Directory>

<VirtualHost *:80>
   DocumentRoot  E:/all/projects/git/dialect-karel/public
</VirtualHost>
```

Update Composer:
```
composer self-update
```


## Ubuntu ##
git clone dialect-karel project.

```
composer install
php artisan migrate REM: optional
```

## Install Laravel

See Laravel [installation](https://laravel.com/docs/5.4#installation).

Download the Laravel installer using Composer:
```
composer global require "laravel/installer"
```

### Variant 1. dialect-karel project

```
composer install
php artisan migrate
```

### Variant 2. Create new project 

Create an empty project:
```
laravel new dialect-karel
```


## GitHub

Clone the git repository to the created 'dialect-karel-git' folder:
```
$ git clone https://github.com/componavt/dialect-karel.git dialect-karel-git
```

Copy all files from Git to the new dialect-karel folder:
```
$ cp -a dialect-karel-git/. dialect-karel/
```

Remove the folder `dialect-karel-git`:
```
rm -rf dialect-karel-git
```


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

# MySQL #
```
CREATE DATABASE dialect-karel;

CREATE USER 'dialect-karel'@'localhost' IDENTIFIED BY 'some password';
GRANT ALL ON `dialect-karel`.* TO 'dialect-karel'@'localhost';
FLUSH PRIVILEGES;
```

## .env
Renamed the .env.example file to .env

Type passwords in the .env file: 
```
DB_DATABASE=dialect-karel
DB_USERNAME=dialect-karel
DB_PASSWORD=secret