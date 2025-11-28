Welcome to the DisciplinaGovernan-aTI wiki!

# rodar os comandos como administrador (root)
sudo su

# Atualiza Lista de Pacotes
apt update && apt upgrade -y 

# se dê problema com ssh desinstalar e instalar novamente
apt purge openssh-client openssh-server

apt install openssh-server
service ssh status
service ssh start

# Instala o OpenNTPD para sincronização de tempo. 
apt install -y openntpd 
# Para o serviço temporariamente para ajustes. 
service openntpd stop 
# Abre um menu interativo para configurar o fuso horário (selecione sua região, como “America/Sao_Paulo”). 
DEBIAN_FRONTEND=text dpkg-reconfigure tzdata 
#Define o servidor NTP brasileiro (pool.ntp.br) para sincronização.
echo "servers pool.ntp.br" | sudo tee /etc/openntpd/ntpd.conf 
# Habilita e inicia o serviço. 
systemctl enable openntpd 
systemctl start openntpd 



# PACOTES MANIPULAÇÃO DE ARQUIVOS
apt install -y xz-utils bzip2 unzip curl git

# Instalar dependências no sistema
apt install -y nano apache2 libapache2-mod-php php-soap php-cas php php-{apcu,cli,common,curl,gd,imap,ldap,mysql,xmlrpc,xml,mbstring,bcmath,intl,zip,redis,bz2}

# atualizar o fuso horário do php
nano /etc/php/8.4/apache2/php.ini
# ctrl + w ( localizar timezone)
#descomentar a linha e colocar 
date.timezone = America/Maceio

#Reinicia o servidor apache
systemctl restart apache2

bash -c 'cat <<EOF > /etc/apache2/conf-available/glpidemo.conf 
<Directory "/var/www/glpidemo/glpi/public/">
    AllowOverride All
    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^(.*)$ index.php [QSA,L]
    Options -Indexes
    Options -Includes -ExecCGI
    Require all granted
    <IfModule mod_php7.c>
        php_value max_execution_time 600
        php_value always_populate_raw_post_data -1
    </IfModule>
    <IfModule mod_php8.c>
        php_value max_execution_time 600
        php_value always_populate_raw_post_data -1
    </IfModule>
</Directory>
EOF' 

# Habilitar o módulo rewrite do apache
a2enmod rewrite

# Habilita a configuração criada
a2enconf glpidemo.conf

# Reinicia o servidor web considerando a nova configuração
systemctl restart apache2

# Criar diretório onde o GLPi será instalado
mkdir /var/www/glpidemo

# Baixar o sistema GLPi
wget -O- https://github.com/glpi-project/glpi/releases/download/10.0.19/glpi-10.0.19.tgz | sudo tar -zxv -C /var/www/glpidemo/

# Movendo diretórios "files" e "config" para fora do GLPi 
mv /var/www/glpidemo/glpi/files /var/www/glpidemo/
mv /var/www/glpidemo/glpi/config /var/www/glpidemo/
# Ajustando código do GLPi para o novo local dos diretórios
sed -i 's/\/config/\/..\/config/g' /var/www/glpidemo/glpi/inc/based_config.php
sed -i 's/\/files/\/..\/files/g' /var/www/glpidemo/glpi/inc/based_config.php


# Ajustar propriedade de arquivos da aplicação GLPi
chown root:root /var/www/glpidemo/glpi -Rf
# Ajustar propriedade de arquivos files, config e marketplace
chown www-data:www-data /var/www/glpidemo/files -Rf
chown www-data:www-data /var/www/glpidemo/config -Rf
chown www-data:www-data /var/www/glpidemo/glpi/marketplace -Rf
# Ajustar permissões gerais
find /var/www/glpidemo/ -type d -exec chmod 755 {} \;
find /var/www/glpidemo/ -type f -exec chmod 644 {} \; 


# Criando link simbólico para o sistema GLPi dentro do diretório defalt do apache
ln -s /var/www/glpidemo/glpi /var/www/html/glpi


# Instalando o Serviço MySQL
apt install -y mysql-server

# Configure o fuso horário no banco de dados  
mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u root -p mysql

#reinicia o servidor mysql
systemctl restart mysql 


# Criando base de dados
mysql -e "create database glpidemo character set utf8"
# Criando usuário
mysql -e "create user 'usuarioglpi'@'localhost' identified by '123456'"
# Dando privilégios ao usuário
mysql -e "grant all privileges on glpidemo.* to 'usuarioglpi'@'localhost' with grant option";


#Instalação FormCreator
cd /tmp
wget https://github.com/pluginsGLPI/formcreator/releases/download/2.13.10/glpi-formcreator-2.13.10.tar.bz2

tar -xjf glpi-formcreator-2.13.10.tar.bz2

mv formcreator /var/www/html/glpi/plugins/