# Informe de pruebas

Todas las órdenes se lanzan desde mi equipo. Las que usan `ansible` se lanzan en el
directorio `ansible/` del repositorio, con el inventario que genera tofu. Hay que hacerlas
en orden: las que paran un servicio lo vuelven a arrancar al final.

## Modificación 1: PHP-FPM en otra máquina

Qué demuestra: el PHP ya no se ejecuta en los servidores web sino en `php`, y la base de
datos solo acepta conexiones de la aplicación desde esa máquina.

### 1.1. Los `.php` los ejecuta la máquina php

* Dónde: en mi equipo, en el directorio `ansible/`
* Orden:

  ```
  ansible php -b -a "systemctl stop php8.4-fpm"
  curl -s -o /dev/null -w "%{http_code}\n" http://www.davidpefierro.org/
  curl -s -o /dev/null -w "%{http_code}\n" http://www.davidpefierro.org/style.css
  ansible php -b -a "systemctl start php8.4-fpm"
  curl -s -o /dev/null -w "%{http_code}\n" http://www.davidpefierro.org/
  ```

* Resultado esperado: con PHP-FPM parado, la página da `503` pero el `style.css` (que
  sirve Apache) sigue dando `200`. Al arrancarlo otra vez, la página vuelve a dar `200`.

### 1.2. La base de datos solo acepta a la aplicación desde php

* Dónde: en mi equipo, en el directorio `ansible/`
* Orden:

  ```
  ansible web1 -m community.mysql.mysql_query -a "login_host=10.10.10.20 login_user=guestbook login_password=Gu3stB00k_2026 login_db=guestbook query='SELECT CURRENT_USER()'"
  ansible php -m community.mysql.mysql_query -a "login_host=10.10.10.20 login_user=guestbook login_password=Gu3stB00k_2026 login_db=guestbook query='SELECT CURRENT_USER()'"
  ```

* Resultado esperado: desde `web1`, con el mismo usuario y contraseña, sale `FAILED` con
  `Host '10.10.10.11' is not allowed to connect to this MariaDB server`. Desde `php` sale
  `SUCCESS` con `"CURRENT_USER()": "guestbook@10.10.10.30"`.

## Modificación 2: NAS con NFS

Qué demuestra: la aplicación está una sola vez, en el disco de datos del nas, y los
servidores web y php la montan por NFS en solo lectura.

### 2.1. El DocumentRoot es el NFS del nas

* Dónde: en mi equipo, en el directorio `ansible/`
* Orden:

  ```
  ansible web1,web2,php -a "findmnt -n -o SOURCE,FSTYPE /var/www/guestbook"
  ```

* Resultado esperado: en `web1`, `web2` y `php` sale la línea
  `10.10.10.40:/srv/nfs/guestbook nfs4`.

### 2.2. Hay una sola copia y los clientes no la pueden modificar

* Dónde: en mi equipo, en el directorio `ansible/`
* Orden:

  ```
  ansible nas -b -m shell -a "echo escrito-en-el-nas > /srv/nfs/guestbook/prueba.txt"
  ansible web1,web2,php -a "cat /var/www/guestbook/prueba.txt"
  ansible web1 -b -a "rm /var/www/guestbook/prueba.txt"
  ansible nas -b -a "rm /srv/nfs/guestbook/prueba.txt"
  ```

* Resultado esperado: el fichero creado en el nas aparece a la vez en las tres máquinas
  (`web1`, `web2` y `php` muestran `escrito-en-el-nas`). Al intentar borrarlo desde `web1`,
  incluso como root, sale `FAILED` con `Read-only file system`. Desde el nas sí se borra
  (`CHANGED`).

## Modificación 3: dos servidores web con HAProxy

Qué demuestra: las peticiones se reparten entre las dos webs y la aplicación sigue
funcionando aunque se caiga una.

### 3.1. HAProxy reparte entre las dos webs

* Dónde: en mi equipo
* Orden:

  ```
  for i in 1 2 3 4; do curl -sI http://www.davidpefierro.org | grep -i X-Servidor; done
  ```

* Resultado esperado: las respuestas alternan entre `x-servidor: web1` y
  `x-servidor: web2` (HAProxy pasa los nombres de las cabeceras a minúsculas, por eso el
  `grep -i`).

### 3.2. Si se cae una web, la aplicación sigue

* Dónde: en mi equipo, en el directorio `ansible/`
* Orden:

  ```
  ansible web2 -b -a "systemctl stop apache2"
  for i in 1 2 3 4; do curl -sI http://www.davidpefierro.org | grep -iE "^HTTP|X-Servidor"; done
  ansible web2 -b -a "systemctl start apache2"
  ```

* Resultado esperado: justo después de parar `web2`, las cuatro respuestas son
  `HTTP/1.1 200 OK` con `x-servidor: web1`; ninguna es un `502` ni un `503`.
