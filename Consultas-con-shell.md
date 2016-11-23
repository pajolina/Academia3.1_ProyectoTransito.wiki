
### 1. Tema:
## Realización de Consultas en el Shell

1) Importamos el models 
```
from autos.models import*
```

2) Sacamos todos los objetos de Provincia
```
Provincias.objects.all()
```
3) Sacamos todos los objetos de Vehículos 
```
 Vehiculos.objects.all()
```
4) Con la variable ps sacamos todas los objetos de Provincia 
```
ps = Provincias.objects.all()
```
5) 
   ```
for p in ps:
    print p
```
6)
```
 for p in ps:
    print "%s - %s" % (p.idprov, p.nombreprov)
```

7)
```
 ps = Provincias.objects.filter(nombreprov__startswith="C")
ps
```

8) 
```
vs = Vehiculos.objects.filter(placa__startswith="L")
vs
```

9) 
```
 ps = Provincias.objects.get(pk=5)
ps
provincia.nombreprov
```

10)
``` 
vs = Vehiculos.objects.filter
vs = Vehiculos.objects.filter(idprov = provincia).all()
vs = Vehiculos.objects.filter(id_prov = provincia).count()
```

11)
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
12) 
```
clases = Clasevehiculo.objects.all()
for c in clases:
    print c
for c in clases:
    print c.descripcion
```
13) 
```
vs = Vehiculos.objects.filter(idprov = provincia, idclasev__descripcion__startswith="A").count()
provincias = Provincias.objects.get(pk=5)
vs
```
14) 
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

