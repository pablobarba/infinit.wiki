# Instalación local de Infinit

Este manual explica cómo preparar el proyecto después de clonarlo y ejecutarlo en una PC con Linux. Los comandos se ejecutan en una terminal. No es una guía de despliegue en producción.

## 1. Requisitos

Necesitás PHP y sus extensiones, Composer, Node.js con npm y acceso a una base de datos MySQL.

El proyecto declara PHP `^8.0.2` en `composer.json`; Composer verificará también los requisitos de las versiones fijadas en `composer.lock`.

Comprobá las herramientas instaladas:

```bash
php -v
composer --version
node --version
npm --version
```

- `php -v`: muestra la versión de PHP, que ejecuta el código del servidor.
- `composer --version`: muestra la versión de Composer, que administra las dependencias PHP.
- `node --version`: muestra la versión de Node.js, que permite ejecutar las herramientas JavaScript.
- `npm --version`: muestra la versión de npm, que instala las dependencias JavaScript.

Si alguno devuelve «command not found», instalá esa herramienta antes de continuar.

## 2. Entrar al proyecto

```bash
cd /home/pbarba/Documents/TestGitRepoInfinit/infinit
```

`cd` cambia la carpeta de trabajo de la terminal a la del proyecto.

Si clonaste el proyecto en otra ubicación, reemplazá la ruta. Ejecutá los siguientes comandos desde esta carpeta.

## 3. Instalar las dependencias PHP

```bash
composer install
```

Este comando descarga las dependencias en `vendor/` y utiliza las versiones de `composer.lock`. Para reproducir la instalación del repositorio, usá `install`, no `update`, que puede cambiar las versiones.

Verificá que las dependencias instaladas cumplan los requisitos del entorno:

```bash
composer check-platform-reqs
```

`composer check-platform-reqs` comprueba que la versión de PHP y sus extensiones satisfagan los requisitos de las dependencias instaladas.

Si Composer indica que falta una extensión de PHP, instalá la extensión correspondiente y repetí la instalación. No omitas la comprobación con `--ignore-platform-reqs`.

## 4. Crear la configuración local

Creá `.env` a partir del ejemplo solamente si todavía no existe:

```bash
if [ ! -f .env ]; then
    cp .env.example .env
fi
```

`if [ ! -f .env ]; then` comprueba que no exista el archivo `.env`. En ese caso, `cp .env.example .env` copia la plantilla para crear la configuración local. `fi` cierra la condición. Así se evita sobrescribir una configuración existente.

Abrí `.env` con tu editor y ajustá los valores de tu entorno:

```dotenv
APP_NAME=Infinit
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=infinit
DB_USERNAME=usuario_local
DB_PASSWORD="contraseña_local"
```

Reemplazá el nombre de la base, el usuario y la contraseña por los reales. `.env` contiene configuración privada y está excluido de Git: no publiques sus credenciales en el repositorio ni en la wiki.

Si `APP_KEY` está vacío, generá la clave de esta instalación local:

```bash
php artisan key:generate
```

`php artisan` ejecuta la herramienta de comandos de Laravel. La opción `key:generate` genera una clave aleatoria y la guarda como `APP_KEY` en `.env`; Laravel la utiliza para cifrar datos, como las cookies.

No regeneres una clave que ya esté configurada. Si estás restaurando una instalación con datos cifrados por Laravel, necesitás conservar la clave original para leerlos.

## 5. Preparar la base de datos

Instalar dependencias no crea una copia de la base de datos del publicado. MySQL debe estar accesible y la base configurada en `.env` debe existir.

Para trabajar con los datos de una instalación existente, restaurá un respaldo en una base local y configurá `.env` para apuntar a esa copia. El procedimiento de importación depende del formato del respaldo.

Para una base nueva y vacía, creala primero en MySQL y luego ejecutá:

```bash
php artisan migrate
```

`php artisan migrate` ejecuta las migraciones pendientes sobre la base configurada en `.env` y registra cuáles se aplicaron.

Las migraciones crean o modifican la estructura; no reproducen automáticamente los datos del publicado. Este manual no valida una instalación completa de la base desde cero.

Si restauraste una base existente, revisá primero las migraciones:

```bash
php artisan migrate:status
```

`php artisan migrate:status` muestra qué migraciones ya se ejecutaron y cuáles están pendientes, sin aplicarlas.

Antes de aplicar migraciones pendientes sobre una base con datos, revisalas y guardá un respaldo. El clon incluye `2024_05_01_053232_add_foreing_cascade.php`, que cambia una clave foránea de `roles_x_profesor`.

No ejecutes `migrate:fresh`, `migrate:refresh` ni seeders sobre una base que quieras conservar sin revisar sus efectos. Algunos seeders del proyecto eliminan registros antes de insertar datos.

## 6. Instalar las dependencias JavaScript

```bash
npm ci
```

Este comando instala las versiones de `package-lock.json` en `node_modules/`. Si esa carpeta ya existe, `npm ci` la reemplaza.

Aunque `package.json` define `npm run dev` y `npm run build`, en el clon revisado no se encontró una configuración de Vite. Las vistas incluyen archivos de `public/` y bibliotecas externas. Por eso esos comandos de compilación no forman parte de este procedimiento de arranque; si necesitás compilar los recursos, primero revisá la configuración y los puntos de entrada.

- `npm run dev`: ejecuta el script `dev`, que en este proyecto inicia Vite para trabajar con los recursos del frontend durante el desarrollo.
- `npm run build`: ejecuta el script `build`, que en este proyecto usa Vite para generar los recursos compilados para publicación.

## 7. Limpiar la configuración e iniciar Laravel

Después de editar `.env`, ejecutá:

```bash
php artisan config:clear
php artisan --version
php artisan serve
```

- `php artisan config:clear`: elimina la caché de configuración para que Laravel vuelva a leer los valores de `.env`.
- `php artisan --version`: muestra la versión de Laravel y permite comprobar que Artisan puede arrancar; no verifica la conexión a la base de datos.
- `php artisan serve`: inicia el servidor web local de desarrollo para abrir la aplicación en el navegador.

Abrí en el navegador:

```text
http://127.0.0.1:8000
```

Mantené la terminal abierta mientras usás la aplicación. Para detener el servidor, presioná `Ctrl+C`. Este servidor es para desarrollo local.

Si el puerto está ocupado, podés usar otro:

```bash
php artisan serve --port=8001
```

`--port=8001` indica que el servidor debe escuchar en el puerto 8001 en lugar del predeterminado.

En ese caso, abrí `http://127.0.0.1:8001` y ajustá `APP_URL` si corresponde.

## 8. Problemas frecuentes

| Error o síntoma | Qué revisar |
| --- | --- |
| No existe `vendor/autoload.php` | Ejecutar `composer install` desde la carpeta del proyecto y comprobar que termine correctamente. |
| `No application encryption key has been specified` | Comprobar que exista `.env`; si `APP_KEY` está vacío, ejecutar `php artisan key:generate`. |
| `could not find driver` | Verificar que PHP tenga el controlador de la base de datos; para MySQL, `pdo_mysql`. |
| `Connection refused` al conectar con MySQL | Revisar que MySQL esté iniciado y que `DB_HOST` y `DB_PORT` sean correctos. |
| `Access denied` al conectar con MySQL | Revisar usuario, contraseña y permisos sobre la base. |
| `Unknown database` | Crear o restaurar la base indicada en `DB_DATABASE`. |
| Faltan tablas o vistas SQL | Revisar la restauración y el estado de las migraciones. |
| Error de escritura en `storage/` o `bootstrap/cache/` | Comprobar que el usuario que ejecuta PHP tenga permisos de escritura en esas carpetas. |

Para consultar el registro de Laravel, si ya fue creado:

```bash
tail -n 100 storage/logs/laravel.log
```

`tail` muestra el final de un archivo. La opción `-n 100` limita la salida a las últimas 100 líneas del registro, donde podés consultar errores recientes.

Si necesitás ayuda, compartí el comando que falló y su mensaje de error, ocultando credenciales y datos personales.

## 9. Por qué clonar no reproduce el publicado

El `.gitignore` excluye `.env`, `vendor/` y `node_modules/`. Estos elementos se configuran o instalan por separado después de clonar.

En la comparación inicial, `infinitFuncional` tenía esos elementos y el clon `infinit` no. Se reprodujo el fallo de arranque del clon por la ausencia de `vendor/autoload.php`.

También se encontraron diferencias de código y de versiones fijadas en `composer.lock`:

| Dependencia | infinitFuncional | infinit |
| --- | --- | --- |
| Laravel | 9.50.1 | 9.47.0 |
| Livewire | 2.11.2 | 2.10.8 |

Instalar las dependencias del clon resuelve su ausencia, pero no iguala ambas versiones del proyecto ni copia la base de datos. Si luego falla una función específica, será necesario revisar el error y las diferencias correspondientes.
