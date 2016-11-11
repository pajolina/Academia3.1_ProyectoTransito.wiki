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
source  /home/paola/misentorno/entorno1/bin/activate 
**Nota:** para desactivarlo colocar el comando deactivate
```

![](https://github.com/alcidestc/imagenes/blob/master/imagenes%20de%20github/imagen1.png)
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

![](https://github.com/alcidestc/imagenes/blob/master/imagenes%20de%20github/imagen2.png)

9) Importamos la base de datos teniendo el sql.
```
psql -U postgres -W -h localhost base_transito < /home/paola/base-respaldo-sql
``` 
![](https://github.com/alcidestc/imagenes/blob/master/imagenes%20de%20github/imagen3.png)

### 4. Creación del proyecto en Django:

10) Activado el entorno ingresamos a la carpeta misdjangos donde tendremos el proyecto y ejecutamos el siguiente comando.
```
django-admin startproject transito_ec
```
11) Configuramos la base de datos en el settings.py.
  
imagen4

12) Con este comando inspectdb realiza una introspección de la base de datos a la que apunta tu archivo de configuración en este caso mimodelo.py

```
python manage.py inspectdb > mimodelo.py
``` 
imagen9

imagen11

13) Creamos las Aplicación en este caso se llama autos.
```
python manage.py startapp autos
``` 

imagen5
14) Agregamos la Aplicación en el settings.py.

imagen6

15) Copiamos el mimodelo.py en el models.py de la Aplicacion (autos).
imagen7

16) Inspeccionamos a la base de datos con los siguientes comandos.

```
python manage.py makemigrations autos
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
``` 
imagen10
imagen8

17) En el navegador se presenta al admin con las entidades.

imagen12

![](https://photos-3.dropbox.com/t/2/AABKR6boiLc6JndSCdfiKWy8AjAR7miQ-ZPBGVMKVNpaGA/12/480411433/png/32x32/1/_/1/2/imagen1.png/EO2kt_IDGIQDIAcoBw/EfVrZCS4WG-y1cEbjd77Vh63FEA6kK-MsdMlmyHHKs8?size=1280x960&size_mode=3)

