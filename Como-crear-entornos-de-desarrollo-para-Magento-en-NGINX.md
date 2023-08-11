# Creación de usuarios para magentos
sudo adduser gnuxdar  
sudo usermod -g www-data gnuxdar  
sudo chown -R gnuxdar:www-data .  
[dentro de e proyecto] su gnuxdar (es el usuario con el que deberiamos desarrollar) 

# Crear llave SSH
ssh-keygen -t rsa  
cat .ssh/id_rsa.pub  

# Instalar Git
sudo apt-get update  
sudo apt-get install git  

# Instalacion de Composer
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"  
php -r "if (hash_file('sha384', 'composer-setup.php') === '906a84df04cea2aa72f40b5f787e49f22d4c2f19492ac310e8cba5b96ac8b64115ac402c8cd292b8a03482574915d1a8') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"  
php composer-setup.php   ó  php composer-setup.php --version=1.10.23  (para unaa version especifica)  
php -r "unlink('composer-setup.php');"  
sudo mv composer.phar /usr/local/bin/composer  (Global install)  
composer self-update 1.10.23  	(cambiar de versiones en composer 1.10.23 ó )  
composer self-update --2		(cambiar de versiones en composer 2 )  
composer self-update --rollback to return to version 1.10.23  
composer clear-cache   

# En caso de error, Correr con composer
composer install (en la carpeta del proyecto)
sudo apt --fix-broken install
composer install --ignore-platform-req=php

# Instalar nginx
sudo apt-get install nginx  

# php
sudo apt-get install php7.4 php7.4-cli php7.4-fpm -y  
sudo apt-get install php7.4-common php7.4-mysql php7.4-opcache php7.4-xml php7.4-gd php7.4-mysql php7.4-intl php7.4-mbstring php7.4-bcmath php7.4-json php7.4-soap php7.4-zip   
php -v  

    PHP 7.4.16 (cli) (built: Mar  5 2021 08:36:10) ( NTS )
    Copyright (c) The PHP Group
    Zend Engine v3.4.0, Copyright (c) Zend Technologies
        with Zend OPcache v7.4.16, Copyright (c), by Zend Technologies

# Instalacion de MySql
sudo  wget https://dev.mysql.com/get/mysql-apt-config_0.8.16-1_all.deb  
sudo dpkg -i mysql-apt-config_0.8.16-1_all.deb  
sudo apt-get update  
sudo apt-get install mysql-community-client  

	Seleccionar la versión 5.7:  
	OK  
	
sudo apt-get update  
sudo apt-get install mysql-server  ó sudo apt-cache policy mysql-server (ubunto 22.04)

	https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-20-04-es  

# Instalar Elasticsearch
[para version php 5.6](https://www.elastic.co/guide/en/elasticsearch/reference/5.6/_installation.html)   
[para version php 7.2](https://www.elastic.co/guide/en/elasticsearch/reference/6.8/zip-targz.html)  
[para version php 7.7](https://www.elastic.co/guide/en/elasticsearch/reference/7.7/targz.html)  
[web](curl -L -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.6.16.tar.gz)   
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.7.1-linux-x86_64.tar.gz  
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.7.1-linux-x86_64.tar.gz.sha512  

shasum -a 512 -c elasticsearch-7.7.1-linux-x86_64.tar.gz.sha512  
tar -xzf elasticsearch-7.7.1-linux-x86_64.tar.gz  
cd elasticsearch-7.7.1/  
./bin/elasticsearch  

# En caso de necesitar librerías adicionales
[phonetic](https://www.elastic.co/guide/en/elasticsearch/plugins/6.8/analysis-phonetic.html)

sudo bin/elasticsearch-plugin install analysis-phonetic

