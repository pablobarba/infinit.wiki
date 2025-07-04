# INSTALACIÓN SERVIDOR LOCAL

## Windows
Instalamos XAMPP(que contien php y mysql) desde la suguiente url: [XAMPP](https://www.apachefriends.org/es/index.html)
![image](https://github.com/user-attachments/assets/89b5596f-6868-4a00-9f64-43da5270c3bd)

En el archivo .exe descargado damos click a siguiente hasta finalizar la instalación.
Veremos el programa ya instalado y para levantar nuestro servidor local es necesario inciar los servicios de PHP y mySql tal como se ve en la imagen.

![image](https://github.com/user-attachments/assets/eb694d86-434b-4c39-82bc-808ea4f29c36)


## Descarga o copia de app en nuestro servidor local

El paquete de la aplicacion se puede bajar desde el siguiente link:

file:///home/pbarba/Documents/infinit.zip

Necesitamos pegar el programa en la siguiente ruta: **c/xampp/htdocs**
En esta ruta pegamos nuestro proyecto descargado.

![image](https://github.com/user-attachments/assets/7d93f71f-5666-4cdd-b577-0c6e1a387178)



Si se quiere tambien se puede descargar el proyecto junto con su codigo fuente.

**Codigo Fuente: https://github.com/pablobarba/infinit.git**

Para ello necesitamos instalar [GIT](https://git-scm.com/downloads/win), nos posicionamos en la carpeta **c/xampp/htdocs** y ejecutamos el siguiente comando desde la terminal:

git clone https://github.com/pablobarba/infinit.git

Luego instalar dependencias de composer, laravel, npm en su ultima version y ejecutar npm run build.
Agregar archivo .env con la configuracion que se desea (Por default se puede tomar la del paquete adjunto arriba).

## Base de Datos

En la instalacion de xampp ya se instala por defecto el motor de base de datos mysql, podemos entrar a **http://localhost/phpmyadmin** para gestionar nuestras bases de datos locales, usamos usuario root sin password (si hay problemas con la conexion mas abajo se encuentra solucion). Si el programa se sube a un servidor modificar la constraseña del usuario root por una segura (modificar archivo .env para que se establezca la conexion con la base de datos)
La aplicacion trabaja con la base de datos infitit, con lo que en principio damos click a nueva e creamos la base de datos **infinit**

![image](https://github.com/user-attachments/assets/33272c4c-83aa-4f3a-8f0e-5eba760241b0)

Damos click a la base **infinit**, sobre el modulo **Importar**, damos click al boton **Choose File** y buscamos nuestro archivo .sql del backup
![image](https://github.com/user-attachments/assets/f3517094-f9fe-44aa-aaaa-3ffdf8d28320)
![image](https://github.com/user-attachments/assets/44a161be-2f9c-4726-9ca1-9e621f888eb9)

Dejo adjunto un archivo de backup que en su momento se genero para tener como modelo:
file:///home/pbarba/Documents/infinit.sql

### ¿Si no puedo entrar a http://localhost/phpmyadmin con usuario?
Si, se presentan el inconveniente de no poder ingresar con un usuario a nuestro administrador de base de datos creamos un usuario para ingresar.
Abrimos la terminal (buscamos el programa cmd en windows) ejecutamos el comando mysql
![image](https://github.com/user-attachments/assets/22926d5f-d7ad-4701-a116-f1d913846ec2)



y a continuacion lanzamos los siguientes comandos:
`CREATE USER 'admin'@'localhost' IDENTIFIED BY '1234';`

`ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '';`

`GRANT ALL PRIVILEGES ON *.* TO 'admin'@'localhost' WITH GRANT OPTION;`

`FLUSH PRIVILEGES;`

`EXIT;`


![image](https://github.com/user-attachments/assets/a50d61e6-974e-44a9-a207-e23376ab5f11)


Con esto podriamos accedes al ambiente http://localhost/phpmyadmin con usuario admin password 1234

### ¿Si no puedo restaurar mi base de datos porque da error?

Es probable que el archivo sql sea pesada y pese mas de lo permitido, podemos solucionar este incidente modificacion en el archivo **C:\xampp\php\php.ini **
Abrimos como administrador buscamos y modificamos las siguientes lineas:

`upload_max_filesize = 100M`

`post_max_size = 100M`

`max_execution_time = 300`

`max_input_time = 300`

`memory_limit = 256M`
Guardamos y cerramos el archivo.
Luego volvemos a repetir el paso de restaurar base de datos:
_Damos click a la base **infinit**, sobre el modulo **Importar**, damos click al boton **Choose File** y buscamos nuestro archivo .sql del backup_

Con esto ya quedaria nuestra base de datos impactada.

## Habilitar el archivo .htaccess para que la aplicación funcione correctamente

Abrir el programa XAMPP y asegurarse de que esté apagado (Damos click a 'Stop' al servicio Apache y mysql).
![image](https://github.com/user-attachments/assets/b74e04e2-49c6-424b-950a-47f12ab314fe)


Buscamos en la siguiente ruta **C:\xampp\apache\conf** el archivo que se llama httpd.conf y abrilo con el Bloc de Notas.

Usar la opción "Buscar" (Ctrl + F o Ctrl + B) y escribí lo siguiente:

`<Directory "C:/xampp/htdocs">`

Cuando se encuentre se visualizara similar a lo siguiente:
![image](https://github.com/user-attachments/assets/8caa2971-4e1c-408b-a25d-75ce512ce692)

En la linea que figura `**AllowOverride None**` la cambiamos por `**AllowOverride All**`
Tal cual se ve en la siguiente imagen
![image](https://github.com/user-attachments/assets/f13b340f-4164-4e57-9913-faca3c0a6e22)

Volvemos a abrir el programa XAMPP y damos start a los servicio Apache y MySql.

Finalmente accedemos a http://localhost/infinit/public/ y esta seria la ruta donde accedemos al programa.

![image](https://github.com/user-attachments/assets/8e4da39f-3a53-411d-acdc-13c3e3f177c7)


apache
Copiar
Editar
<Directory "C:/xampp/htdocs">
    Options Indexes FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
Cambiá la línea que dice:

css
Copiar
Editar
AllowOverride None
por:

css
Copiar
Editar
AllowOverride All
Guardá el archivo (Archivo > Guardar) y cerralo.

Volvé a XAMPP y hacé clic en Start para iniciar Apache.



------

 LAMP(linux php mysql)

`sudo apt install -y apache2 mysql-server php libapache2-mod-php php-mysql`

Adjuntar paquete compilado. ->
pegar en 
httpdocs
var/www/html (linux)



crear usuario phpmyadmin
CREATE USER 'admin'@'localhost' IDENTIFIED BY '1234';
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