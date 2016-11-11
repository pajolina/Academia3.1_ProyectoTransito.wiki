![](https://ec.universianews.net/wp-content/uploads/sites/12/utpl-624x306.jpg)


### 1. Tema:
## Desarrollo del Proyecto Transito

### 2. Objetivo:

Tener en cuenta los pasos a seguir para la elaboración de cualquier proyecto, en nuestro caso el proyecto final de esta materia y así aprender y no tener dificultad alguna. 

### 3. Proceso de Desarrollo:

 Antes de realizar debemos realizar varios pasos e instalar postresql 

1) Instalación de Base de datos Postgres.

```
sudo apt-­get install  postgresql
``` 
2) Instalación de  Python.

```
sudo apt-get update
     sudo apt-get install python.dev
     sudo apt-get install python.dev tools
     sudo apt-get install python-setuptools
```
3) Para la creación de entorno virtual instalamos
```
sudo easy_install pip
sudo pip install virtualenv
sudo easy_install virtualenv
```
4) Se crea una carpeta en su pc para luego crear un entorno con el siguientes comandos. 
```
virtualenv  /home/paola/entorno/entorno1

```

5) Para activa el entorno. 
```
source  /home/paola/entorno/entorno1/bin/activate 
Nota para desactivarlo colocar el comando deactivate

```
6) Dentro del entorno instalar ipython y Django. 
```
pip install django==1.8
pip install ipython
pip install psycopg2
```
7) Luego de hacer todas estas instalaciones ingresamos a postgres.
```
psql -U postgres
``` 
8) Luego de hacer todas estas instalaciones ingresamos a postgres para crear la base de datos Transito.
```
psql -U postgres
create database base_transito owner postgres:
``` 
9) Luego de hacer todas estas instalaciones ingresamos a postgres para crear la base de datos Transito.
```
psql -U postgres
create database base_transito owner postgres:
``` 
![](file:///home/paola/imagenes%20de%20github/basededatos.png)
10) Importamos la base de datos teniendo el sql.
```
psql -U postgres -W -h localhost base_transito < /home/paola/base-respaldo-sql
``` 

### 4. Creación del proyecto en Django:

11) Activado el entorno ingresamos a la carpeta misdjangos donde tendremos el proyecto y ejecutamos el siguiente comando.
```
django-admin startproject transito_ec
```
12) Activado el entorno ingresamos a la carpeta misdjangos donde tendremos el proyecto y ejecutamos el siguiente comando.
```
django-admin startproject transito_ec
``` 