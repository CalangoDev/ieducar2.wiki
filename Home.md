# i-Educar versão 2.0

## Introdução

## Instalação

### Usando Composer

    cd my/project/dir
    git clone https://github.com/goldblade/ieducar2.git
    cd ieducar2
    php composer.phar install

### Virtual Host

Necessário para o uso do Zend Framework e você poderá acessar através por exemplo de http://ieducar e  http://ieducar.local ou a critério da sua escolha, você também pode colocar na pasta raiz do apache exemplo: /var/www caso assim deseje. Crie um arquivo chamado ieducar.local no diretório /etc/apache2/sites-available/ com o seguinte conteúdo:

    <VirtualHost *:80>
        DocumentRoot "/vagrant/ieducar2/public"
        ServerName ieducar.local
        ServerAlias ieducar.local
        SetEnv APPLICATION_ENV "production"
        ErrorLog "/var/log/apache2/ieducar.local-error.log"
        CustomLog "/var/log/apache2/ieducar.local-custom.log" common
       <Directory "/vagrant/ieducar2/public">
            Options Includes FollowSymLinks
	    DirectoryIndex index.php
	    AllowOverride All
            Order allow,deny
	    Allow from all
       </Directory>
    </VirtualHost>

Ative o VHost:

    # a2ensite ieducar.local

Edite o arquivo /etc/hosts (no Windows esse arquivo fica em C:\WINDOWS\system32\drivers\etc\hosts) e adicione a seguinte linha:

    127.0.0.1      ieducar.local

Reinicie o Apache:

    # /etc/init.d/apache2 restart

Se tiver no Ubuntu:

    # sudo service apache2 reload

Acesse o endereço  http://ieducar.local. Se tudo estiver correto, a tela inicial irá aparecer.

### Configurando acesso ao SGDB
 
Altere o arquivo de configuração global.php localizado em:

    Se for usar Postgres use a seguinte configuração:

    # nano config/autoload/global.php

    'doctrine' => array(
        'connection' => array(
            'orm_default' => array(
                'driverClass' => '\Doctrine\DBAL\Driver\PDOPgSql\Driver',
                'params' => array(
                    'host' => 'localhost',
                    'port' => '5432',
                    'user' => 'postgres',
                    'password' => 'postgres',
                    'dbname' => 'ieducar'
                ),
            ),
        ),
    ),

    Caso use o MySQL:

    'doctrine' => array(
                'connection' => array(
                        'orm_default' => array(
                                'driverClass' => 'Doctrine\DBAL\Driver\PDOMySql\Driver',
                                'params' => array(
                                        'host' => 'localhost',
                                        'port' => '3306',
                                        'user' => 'root',
                                        'password' => '',
                                        'dbname' => 'ieducar',
                                        'charset' => 'UTF8'
                                )
                        )
                )
        )

      A alteração consiste em mudar o driverClass de acordo com o SGDB escolhido e 
    os parâmetros de acesso ao banco como host, port, user, password, dbname...

   

