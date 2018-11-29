# Installation

## Get sources
```shell
cd /var/www/
git clone https://github.com/Chewbaka69/PlexShare.git plexshare
```
## Conf Apache

## Conf NginX
Source: https://fuelphp.com/docs/installation/instructions.html#/nginx
```nginx
server {
    server_name plexshare.com; # replace by your domain name here

    # make sure Nginx can write to these files
    access_log /var/log/nginx/plexshare_access.log;
    error_log /var/log/nginx//plexshare_error.log;
    root /var/www/plexshare/public;
    # This is the default configuration that you can adapt it to your installation

    location / {
        index index.php;
        try_files $uri $uri/ /index.php$is_args$args;
    }

    location ~ \.php$ {
        include /etc/nginx/fastcgi_params;
        fastcgi_pass 127.0.0.1:9000;
        fastcgi_index index.php;
        fastcgi_param FUEL_ENV "production";
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```

## DataBase

You need to create a database, its user and its password.
Ex: Database: plexshare
User: plexshare
password: eraxelp

## Configuration of the application

You need to go to this URL:
http://yourdomain/install

And now you have just to follow the step.