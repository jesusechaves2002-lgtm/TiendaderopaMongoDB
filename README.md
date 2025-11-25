
# Tienda de Ropa — MongoDB BD NoSQL

<p align="center">
  <img src="img/logo.png" alt="Logo Tienda de Ropa" width="280">
</p>


> Base de datos NoSQL para una tienda de ropa

---

### 1. Crear la base de datos
<p align="center">
  <img src="img/2.jpg" alt="Crear la tabla de la base de datos" width="700">
</p>

### 2. Crear el catalogo

```js
use tienda_ropa
db.createCollection("productos")
```

## Estructura de la Base de Datos

- **Base de datos**: `tienda_ropa`  
- **Colección principal**: `productos`

###  Esquema del documento (`productos`)

<p align="center">
  <img src="img/crear.jpg" alt="Atributos de la tabla" width="700">
</p>

### 2. Inserción Masiva de Datos (insertMany)

 **100 registros** iniciales para poblar la colección `productos`.  
Se ejecutan en **mongosh**.

```js
db.productos.insertMany
```
<p align="center">
  <img src="img/insertar1.jpg" alt="Insertar datos" width="700">
</p>
<p align="center">
  <img src="img/insertar2.jpg" alt="Insertar datos" width="700">
</p>
<p align="center">
  <img src="img/insertar3.jpg" alt="Insertar datos" width="700">
</p>

**Se cargan** se aprueba con exito cada registro **Vista de los 10 primeros**
<p align="center">
  <img src="img/10primeros.jpg" alt="Atributos de la tabla" width="700">
</p>

### 3. Consultas Básicas en **mongosh**

## Actalizar
**Para** modificar datos se usa:
```js
db.productos.updateOne
```
Por ejemplo el cambio del nombre de un producto tipo `camisa`.
<p align="center">
  <img src="img/actualizar.jpg" alt="Atributos de la tabla" width="700">
</p>


## Eliminar
**Para** eliminar datos se usa:
```js
db.productos.deleteMany
```
Por ejemplo eliminar una categoria en especial como `zapatos`.
<p align="center">
  <img src="img/eliminar.jpg" alt="Atributos de la tabla" width="700">
</p>


## Selección
**Para** selecionar datos se usa:
```js
db.productos.find()
```
Por ejemplo selecionar una categoria o todos los productos como `camisa`,**Para** selecionar datos se usa:,`accesorios`. **Ejemplo:**  Muestra solo el primero de varios.
<p align="center">
  <img src="img/selec.jpg" alt="Atributos de la tabla" width="700">
</p>



### 4. Consultas con filtros y operaciones

## Filtrar por categoría
**Para** selecionar una actegoria de datos se usa:
```js
db.productos.find(
  { }
)
```
Por ejemplo filtrar una categoria o todos los productos como `camisa`,`pantalon`,`accesorios`. **Ejemplo:**  Muestra solo el primero de varios.
<p align="center">
  <img src="img/cate.jpg" alt="Atributos de la tabla" width="700">
</p>

## Filtrar por precio
**Para** filtrar  datos se usa:
```js
db.productos.find(
  { { $lt: } }
)
```
Por ejemplo filtrar por un los precios que sean menos a 34. **Ejemplo:**  Muestra solo el primero de varios.
<p align="center">
  <img src="img/preci.jpg" alt="Atributos de la tabla" width="700">
</p>


## Filtrar por talla y color
**Para** filtrar  datos se usa:
```js
db.productos.find(
  {}
)
```
Por ejemplo filtrar por un la la talla `M`y el color`Blanco`. **Ejemplo:**  Muestra solo el primero de varios.
<p align="center">
  <img src="img/color.jpg" alt="Atributos de la tabla" width="700">
</p>



### 5. Consultas de Agregación estadisticas

En MongoDB se puede obtener estadísticas usando los comadnos de `aggregate()` y de algunos operadores como `$group`, `$sum`, `$avg`, `$max` `$min`.

## Contar
**Para** contar datos se usa:
```js
db.productos.aggregate([
  { 
    $count:
  }
])
```
Por ejemplo contar todos los productos que hay, antes teniamos 100, pero como eliminamos la categoria zapatos quedan 75
<p align="center">
  <img src="img/contar.jpg" alt="Atributos de la tabla" width="700">
</p>
> Este número es la métrica más básica para entender la escala del inventario. Confirma que los 100 productos iniciales están en la base de datos, sirviendo como una verificación rápida de la integridad de los datos.


## Sumar
**Para** sumar datos se usa:
```js
db.productos.aggregate([
  {
    $sum:
  }
])
```
Por ejemplo sumar todos los productos del inventario de  `precio` x  `stock`que hay.
<p align="center">
  <img src="img/suma.jpg" alt="Atributos de la tabla" width="700">
</p>
> Esta cifra es crucial para la gestión financiera y contable. Representa el valor monetario de todo el inventario disponible, un indicador clave del capital inmovilizado de la empresa y su potencial de ingresos.



## Promedio
**Para** sacar el promedio de los datos se usa:
```js
db.productos.aggregate([
  {
    $avg:
  }
])
```
Por ejemplo ssacar el promedio de cada categoria.
<p align="center">
  <img src="img/prome.jpg" alt="Atributos de la tabla" width="700">
</p>
> El precio promedio ayuda a definir el posicionamiento de la tienda de ropa. Comparar este promedio entre diferentes categorías  puede revelar qué segmentos de productos son más costosos y guiar estrategias de precios.