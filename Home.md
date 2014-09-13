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

Você pode criar também um arquivo de configuração local só para as configurações de conexões como:

    # nano config/autoload/doctrine.local.php

    <?php
    return array(
        'doctrine' => array(
        'connection' => array(
            'orm_default' => array(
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
    );
   
Ainda não testei a portabilidade em outros SGDB's, para inicio do projeto a homologação e testes está sendo feito no Postgres na sua versão mais recente.

Crie a base de dados no Postgres que vai usar no exemplo criamos com o nome de ieducar, é preciso criar os seguintes schemas

* cadastro
* historico
* acesso
* portal
* pmidrh
* urbano 
* cep

Exemplo de comando para criar o schema no postgres:

    CREATE SCHEMA cadastro;

### Usando o Doctrine para criar as tabelas e popular a base de dados

Digite o seguinte comando:

    # ./vendor/bin/doctrine-module orm:validate-schema
    [Mapping]  OK - The mapping files are correct.
    [Database] FAIL - The database schema is not in sync with the current mapping file.

Verificamos que o Mapping das entidades está correta e o banco de dados não esta sycronizado, para sincronizar utilizaremos o seguinte comando:

    # ./vendor/bin/doctrine-module orm:schema-tool:create
    ATTENTION: This operation should not be executed in a production environment.

    Creating database schema...
    Database schema created successfully!

Pronto estrutura do banco foi criada, agora vamos utilizar o data-fixture do doctrine para popular a base de dados com os dados necessários para o funcionamento básico do sistema

    # ./vendor/bin/doctrine-module data-fixture:import

Essa etapa pode demorar um pouco, então aproveite para tomar um bom café :D 

Agora configure permissões de escrita para a seguinte pasta:

    # chmod -R 777 data/DoctrineORMModule/Proxy/

Agora teste acessando pelo o navegador o endereço http://ieducar.local e digite as credenciais de acesso usuário: admin senha: admin

### Testes

Configure o arquivo de configuração de testes:

    # nano config/test.config.php

     return array(
        'doctrine' => array(
            'connection' => array(
                'orm_default' => array(
                    'params' => array(
                        'host' => 'localhost',
                        'port' => '5432',
                        'user' => 'postgres',
                        'password' => 'postgres',
                        'dbname' => 'ieducar_test'
                    ),
                ),
            ),
        ),
    );

Note que utilizamos acima outra base de dados chamada ieducar_test, é preciso criar nelas os schemas que nem foi feito no banco de dados da aplicação. Você pode fazer um teste utilizando o comando:

    #  ./vendor/bin/phpunit -c module/Drh/tests/phpunit.xml
    PHPUnit 4.2.5 by Sebastian Bergmann.
    Configuration read from /Users/eduardojunior/projetos/ieducar/module/Drh/tests/phpunit.xml
    ...............

    Time: 4.76 minutes, Memory: 73.75Mb

    OK (15 tests, 60 assertions)

    Generating code coverage report in Clover XML format ... done

    Generating code coverage report in HTML format ... done

Como vimos acima meu teste foi realizado com sucesso. Se aparecer algo diferente disso é possível que esteja faltando algo na configuração do acesso ao banco.