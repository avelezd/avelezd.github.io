---
layout: post
title: Como instalar PostgreSQL 10.10 en Ubuntu 18.04
image: /images/articles/defaultbk.png
resume: post NO PUBLICADO sobre la instalacion de postgresql
---

En este articulo describe los siguientes pasos:

* Instalar PostgreSQL desde línea de comandos
* Crear usuarios y bases de datos usando psql
* Configurar DBeaver para administrar las bases de datos

Este es un sencillo tutorial que escribí mientras instalaba sobre  mi Ubuntu 18.04 Bionic Beaver un motor de base de datos PostgreSQL 10.10, luego con la ayuda de terminal interactiva de PostgreSQL (**psql**) crear un nuevo usuario y una nueva base de datos  asociado al usuario de mi maquina, finalmente para la administración y manipulación de los datos elegí el cliente SQL DBveaber.

![PostgreSQL Logo](/images/articles/postgresql_logo280x247.jpg)
![DBeaver Logo](/images/articles/dbeaver_logo352x137.png)

La mayor parte de la información la encontré en [How To Install and Use PostgreSQL on Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-18-04), si desea ampliar la información de este árticulo le recomiendo que lo lea.

## Instalando PostgreSQL
Los repositorios de Ubuntu por defecto contienen los paquetes de Postgres, por lo que se puede instalar directamente usando `apt`:

```
 sudo apt update
 sudo apt install postgresql postgresql-contrib
```

### *¿Que es postgresql-contrib?*
*El paquete llamado `contrib`, según se describe en [PostgreSQL 10 High Performance](https://subscription.packtpub.com/book/big_data_and_business_intelligence/9781788474481/1/ch01lvl1sec16/postgresql-contrib), contiene módulos que hacen parte del core de postgreSQL pero que no son necesarias para su funcionamiento, lo cual no me resultó muy claro, así que busqué un poco más y encontré en la documentación oficial de PostgreSQL un dato más concreto.*

*`contrib` parece ser un grupo de módulos útiles que aún se encuentran en un estado muy experimental, que muy pocas personas usan, como lo describen en [Appendix F. Additional Supplied Modules](https://www.postgresql.org/docs/current/contrib.html). Está respuesta tampoco me resultó del todo clara pero parece que algunas de las herramientas de análisis que incluye pueden ser útiles, así que lo instalé de todos modos pero NO es necesario para el proceso que estamos haciendo.*


Luego de la instalación se crea una nueva cuenta de usuario de Ubuntu llamada **postgres**, si se ejecuta el comando **`cat /etc/passwd | grep postgres`** en la terminal y el resultado debería ser muy similar a esto:

![Usuario postgres ubuntu](/images/articles/etc_password_postgres.png)

Esto sucede porque por defecto PostgreSQL está configurado para usar el tipo de autenticación `ident`, el cual permite utilizar un usuario del sistema operativo como usuario válido de la base de datos. PostgreSQL soporta multiples métodos para la autenticación de clientes, si desea conocer más sobre configuraciones alternativas puede referirse a [PostgreSQL Administrator's Guide](http://www.postgresql.org/docs/current/static/admin.html).

En este momento el motor de base de datos está instalado y funcionando, para poder usarlo vamos a cambiar de usuario por nuevo creado por defecto usando.

```
sudo -i -u postgres
```
desde ahí directamente se puede ejecutar la terminal interactiva de PostgreSQL conocida como **psql**, ejecutando el comando:

```
pslq
```

psql es el front-end terminal-based para PostgresQL, permite interactuar directamente con el motor de base de datos, para más información acerca de psql refierase al documento oficial de [psql](https://www.postgresql.org/docs/12/app-psql.html)  

![Ususario Postgres](/images/articles/psql_prompt.png)

Al momento de iniciar el prompt con el usuario postgres debería obteber una imagen similar a la anterior, desde este punto vamos a poder  administrar el motor de la base de datos, inicialmente el usuario postgres está conectado a una base de datos con el mismo nombre. A esta altura tenemos instalado un motor de base de datos funcional, lo que vamos a hacer en adelante será crear un nuevo usuario asociado a un usuario existente en nuestra máquina.


## Configuración básica usando psql

```
\l
```
Lista de las bases de datos existentes.

```
\du
```
Lista de usuarios existentes en la base de datos.
 

```javascript
function fancyAlert(arg) {
  if(arg) {
    $.facebox({div:'#foo'})
  }
}
```

