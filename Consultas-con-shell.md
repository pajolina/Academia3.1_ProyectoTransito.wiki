
### 1. Tema:
## Realización de Consultas en el Shell

1) Importamos el models 
```
from autos.models import*
```
![](https://github.com/pajolina/imagenes-shell/blob/master/imagenesshell/importarmodelo.png)

2) Sacamos todos los objetos de Provincia
```
Provincias.objects.all()
```
![](https://github.com/pajolina/imagenes-shell/blob/master/imagenesshell/sacaprovincias.png)

3) Sacamos todos los objetos de Vehículos 
```
 Vehiculos.objects.all()
```
![](https://github.com/pajolina/imagenes-shell/blob/master/imagenesshell/sacavehiculos.png)

4) Con la variable ps sacamos todas los objetos de Provincia 
```
ps = Provincias.objects.all()
```
![](https://github.com/pajolina/imagenes-shell/blob/master/imagenesshell/imprimeobjetosprovincia.png)

5) Se imprime las provincias
   ```
for p in ps:
    print p
```
6) Se consulta la provincia con su id 
```
 for p in ps:
    print "%s - %s" % (p.idprov, p.nombreprov)
```
![](https://github.com/pajolina/imagenes-shell/blob/master/imagenesshell/sacaprovinciaspor_id_nombre.png)

7) Filtramos por el nombre de la provincia con startswith que tengan la letra C
```
 ps = Provincias.objects.filter(nombreprov__startswith="C")
ps
```

8)  Filtramos los vehiculos que tenga placa con la letra L
```
vs = Vehiculos.objects.filter(placa__startswith="L")
vs
```
![](https://github.com/pajolina/imagenes-shell/blob/master/imagenesshell/filtravehiculosplaca.png)

9)  Se consulta el nombre de la provincia que tenga el id 5 
```
 ps = Provincias.objects.get(pk=5)
ps
provincia.nombreprov
```

![](https://github.com/pajolina/imagenes-shell/blob/master/imagenesshell/sacalaprovincialoja52.png)

10) Filtramos cuantos vehiculos hay en la provincia 
``` 
vs = Vehiculos.objects.filter
vs = Vehiculos.objects.filter(idprov = provincia).all()
vs = Vehiculos.objects.filter(id_prov = provincia).count()
```
![](https://github.com/pajolina/imagenes-shell/blob/master/imagenesshell/sacalaprovincialoja52.png)

11) En la consulta filtramos el nombre de la provincia y el número de vehículos 
```
 provincias = Provincias.objects.all()
for p in provincias:
    nombre = p.nombreprov
    vs = Vehiculos.objects.filter(idprov = provincia).count()
    diccionario = {'provincia': nombre, 'num_vehiculos':vs}
    lista.append(diccionario)
print diccionario
print lista
```
![](https://github.com/pajolina/imagenes-shell/blob/master/imagenesshell/sacarnum_vehiculosyprovincias.png)

12) Con esta consulta sacamos todos los objetos de la clase Clasevehiculo y la descripción 
```
clases = Clasevehiculo.objects.all()
for c in clases:
    print c
for c in clases:
    print c.descripcion
```
![](https://github.com/pajolina/imagenes-shell/blob/master/imagenesshell/descripcion12.png)

13) Consultamos filtrando el id de provincia, idclase del vehículo y la descripción con la letra A  
```
vs = Vehiculos.objects.filter(idprov = provincia, idclasev__descripcion__startswith="A").count()
provincias = Provincias.objects.get(pk=5)
vs
```
14) Se filtra el nombre del tipo de vehículo y el número 
```
tipos = Tipovehiculo.objects.all()
vs = vehiculos.objects.all()
for t in tipos:
    nombre = t.nombretipov
    vs = Vehiculos.objects.filter(idtipov = t).count()
    diccionario = {'tipos':nombre, 'num_vehiculos':vs}
    lista.append(diccionario)
    print diccionario
    lista = []
```
![](https://github.com/pajolina/imagenes-shell/blob/master/imagenesshell/tiposvehiculos.png)
