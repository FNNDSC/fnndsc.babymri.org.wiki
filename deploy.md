
### FNNDSC

#### Build the application
```
fnndsc.babymri.org(master)$ polymer build
```

#### Move build to server location (replace me by your username)
```
fnndsc.babymri.org(master)$ scp -rv build/default/* me@fnndsc.childrens.harvard.edu:/var/www/html/
```

#### TURN OFF FORCED HTTPS (for now)

#### Add .htaccess for proper client side routing
```
me@fnndsc.childrens.harvard.edu$> cd /var/www/html/
me@fnndsc.childrens.harvard.edu$> vim .htaccess
<Content of .htaccess>
<IfModule mod_rewrite.c>
        Options +FollowSymLinks
        IndexIgnore */*
        RewriteEngine On
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteCond %{REQUEST_FILENAME} !-d
        RewriteRule (.*) index.html
</IfModule>
```

### Apache2 server setup

#### Enable mod_rewrite
```
me@fnndsc.childrens.harvard.edu$> a2enmod rewrite
```

#### Allow rewrite in the folder that hosts the website
```
me@fnndsc.childrens.harvard.edu$> sudo vim /etc/apache2/apache2.conf
// make sure AllowOverride is All
<Directory /var/www/>
    Options Indexes FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>
```

#### Restart Apache2
```
me@fnndsc.childrens.harvard.edu$> sudo service apache2 restart
```