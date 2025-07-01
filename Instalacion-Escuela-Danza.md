### INSTALACIÓN SERVIDOR LOCAL

## Windows
Instalamos XAMPP(que contien php y mysql) desde la suguiente url: [XAMPP](https://www.apachefriends.org/es/index.html)
![image](https://github.com/user-attachments/assets/89b5596f-6868-4a00-9f64-43da5270c3bd)

En el archivo .exe descargado damos click a siguiente hasta finalizar la instalación.
Veremos el programa ya instalado y para levantar nuestro servidor local es necesario inciar los servicios de PHP y mySql tal como se ve en la imagen.

## Descarga o copia de app en nuestro servidor local



 LAMP(linux php mysql)

`sudo apt install -y apache2 mysql-server php libapache2-mod-php php-mysql`

fuentes: https://github.com/pablobarba/infinit.git
git clone https://github.com/pablobarba/infinit.git

Adjuntar paquete compilado. ->
pegar en 
httpdocs
var/www/html (linux)



crear usuario phpmyadmin
CREATE USER 'admin'@'localhost' IDENTIFIED BY 'tu_contraseña_segura';
GRANT ALL PRIVILEGES ON *.* TO 'admin'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;
EXIT;

ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '';
FLUSH PRIVILEGES;
EXIT;



http://localhost/phpmyadmin

accedemos con root sin credenciales (solo para ambientes locales, si se sube a un servidor crear ususario con password)

2️⃣ Crear la base de datos (si no existe):
En el panel izquierdo → Clic en "Nueva".

Poné el nombre: infinit

Elegí Collation: utf8mb4_unicode_ci (para ser coherente con el archivo).

Clic en "Crear".


3 Importar ARCHIVO
/etc/php/8.1/apache2/php.ini   (admin)

modificar las siguientes lineas

upload_max_filesize = 100M
post_max_size = 100M
max_execution_time = 300
max_input_time = 300
memory_limit = 256M


--sudo systemctl restart apache2

--CREATE DATABASE infinit;

4 importar backup de base de datos



---

Buscá este bloque:

apache
Copiar
Editar
<Directory /var/www/>
    Options Indexes FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
Cambiás AllowOverride None a:

apache
Copiar
Editar
AllowOverride All


sudo a2enmod rewrite
sudo systemctl restart apache2 LINUX

reiniciar servicio wamp


----INGRESAR A 

http://localhost/infinit/public/