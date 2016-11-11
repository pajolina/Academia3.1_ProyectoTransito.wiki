![](https://ec.universianews.net/wp-content/uploads/sites/12/utpl-624x306.jpg)


### 1. Tema:
## Desarrollo del Proyecto Transito

### 2. Objetivo:

Tener en cuenta los pasos a seguir para la elaboración de cualquier proyecto, en nuestro caso el proyecto final de la materia que se esta cursando y así aprender para no tener dificultad alguna. 

### 3. Proceso de Desarrollo:

Para realizar el proceso de desarrollo del proyecto debemos seguir los siguientes comandos:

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
virtualenv  /home/paola/misentornos/entorno1
```

5) Para activa el entorno. 
```
source  /home/paola/misentornos/entorno1/bin/activate 
```
**Nota:** para desactivarlo colocar el comando deactivate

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

### 3.1 Importación de la Base de Datos:

9) Importamos la base de datos teniendo el sql.
```
psql -U postgres -W -h localhost base_transito < /home/paola/base-respaldo-sql
``` 
![](https://github.com/alcidestc/imagenes/blob/master/imagenes%20de%20github/imagen3.png)

### 3.2. Creación del proyecto en Django:

10) Activado el entorno ingresamos a la carpeta misdjangos donde tendremos el proyecto y ejecutamos el siguiente comando.
```
django-admin startproject transito_ec
```
11) Configuramos la base de datos en el settings.py.
  
![](https://github.com/alcidestc/imagenes/blob/master/imagenes%20de%20github/imagen4.png)

### 3.3. Empleo de inspectdb:

12) Con este comando inspectdb realiza una inspección de la base de datos a la que apunta tu archivo de configuración en este caso mimodelo.py

```
python manage.py inspectdb > mimodelo.py
``` 
![](https://github.com/alcidestc/imagenes/blob/master/imagenes%20de%20github/imagen9.png)


13) Creamos las Aplicación en este caso se llama autos.
```
python manage.py startapp autos
``` 
![](https://github.com/alcidestc/imagenes/blob/master/imagenes%20de%20github/imagen5.png)

14) La aplicación autos ya creada dentro del proyecto transito_ec

![](https://github.com/alcidestc/imagenes/blob/master/imagenes%20de%20github/imagen11.png)

15) Copiamos el mimodelo.py en el models.py de la Aplicacion (autos).

![](https://github.com/alcidestc/imagenes/blob/master/imagenes%20de%20github/imagen7.png)


16) Agregamos la Aplicación autos en el archivo settings.py del proyecto transito_ec.

![](https://github.com/alcidestc/imagenes/blob/master/imagenes%20de%20github/imagen6.png)



17) Inspeccionamos a la base de datos con los siguientes comandos.

```
python manage.py makemigrations autos
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
``` 
![](https://github.com/alcidestc/imagenes/blob/master/imagenes%20de%20github/imagen10.png)

18) Imagen donde migramos y todo sale con éxito.

![](https://github.com/alcidestc/imagenes/blob/master/imagenes%20de%20github/imagen8.png)


19) En el navegador se presenta al admin con las entidades.

![](https://github.com/alcidestc/imagenes/blob/master/imagenes%20de%20github/imagen12.png)

20) Podemos ingresar al cualquier de las entidades en este caso vehiculos.

![](https://github.com/alcidestc/imagenes/blob/master/imagenes%20de%20github/tablavehiculos)

