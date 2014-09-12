# i-Educar versão 2.0

## Introdução

## Instalação

### Usando Composer

    cd my/project/dir
    git clone https://github.com/goldblade/ieducar2.git
    cd ieducar2
    php composer.phar install

### Virtual Host

    <VirtualHost *:80>
        DocumentRoot "/vagrant/ieducar2/www/public"
        ServerName ieducar.local
        ServerAlias ieducar.local
        SetEnv APPLICATION_ENV "production"
        ErrorLog "/var/log/apache2/ieducar.local-error.log"
        CustomLog "/var/log/apache2/ieducar.local-custom.log" common
       <Directory "/vagrant/ieducar2/www/public">
            Options Includes FollowSymLinks
	    DirectoryIndex index.php
	    AllowOverride All
            Order allow,deny
	    Allow from all
       </Directory>
    </VirtualHost>