
### FNNDSC

#### Build the application
```
me@mylaptop$> cd ~/src/fnndsc.babymri.org
me@mylaptop$> polymer build
```

#### TURN OFF FORCED HTTPS (for now)
```
me@mylaptop$> vim index.html
// uncomment when https connection setup
//
// if (window.location.hostname === 'fnndsc.childrens.harvard.edu') {
//  'https:'!==window.location.protocol&&(window.location.protocol='https');
// }
````

#### Add .htaccess for proper client side routing
```
me@mylaptop$> vim .htaccess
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

#### Move build to server
(replace `me` and `server` as needed)
```
me@mylaptop$> scp -rv build/default/* me@server:/var/www/html/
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