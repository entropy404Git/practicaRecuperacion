

# INSTITUTO TECNOLÓGICO NACIONAL MILPA ALTA II

## Migración de una base de datos en MariaDB

**Materia:** Administración de Bases de Datos

**Práctica 2:** Migración de una base de datos en MariaDB

**Alumno:** José Eduardo Nápoles Sánchez

**Profesor:** Diego Alberto Bollas Paredes

---

## Introducción:

En esta practica se realizara la migración de una base de datos en MariaDB. Creando una base de datos de origen llamada `biblioteca` y tambien crearemos otra llamada `biblioteca_nueva` para trasladar su estructura y sus datos.

 utilizaremos la terminal para generar respaldos, exportar e importar la información. Se realizaran diferentes pruebas para comprobar que las tablas, los registros, la vista y las restricciones se hayan migrado correctamente.

## Desarrollo

### (1) Crear la base de datos de origen

creo la base de datos con un poderosisimo `CREATE DATABASES` `biblioteca` en MariaDB y seleccionamos esta base para trabajar.

![Creación de la base de datos](../imagenes/01_creacion_bd_biblioteca.png)

Después creamos las tablas `autores` y `libros`. La tabla `libros` contiene una clave foránea llamada `autor_id`, que establece la relación con la tabla `autores`.

![Creación de la tabla autores](../imagenes/02_creacion_tabla_autores.png)

![Creación de la tabla libros](../imagenes/03_creacion_tabla_libros.png)

inserto a tres autores y verificamos los registros mediante `SELECT`

![Inserción de autores](../imagenes/04_insercion_datos_autores.png)

se agregan cuatro libros relacionados con los autores registrados y comprobamos la información.

![Inserción de libros](../imagenes/05_insercion_datos_libros.png)

Se crea la vista `v_libros_autor` esto permite consultar los títulos, años y nombres de los autores con la combinacion de ambas tablas.

![Creación y verificación de la vista](../imagenes/06_creacion_y_verificacion_vista.png)

### (2) Registrar los datos del origen

se consulta la cantidad de registros de las tablas antes de realizar la migracióon `autores` y `libros` y se obtienen sus valores de checksum que utilizaran para comprobar que la informacion se haya transferido correctamente

 resultados:

| Comprobación | Resultado |
|---|---:|
| Autores | 3 |
| Libros | 4 |
| Checksum de autores | 4192191419 |
| Checksum de libros | 1759993422 |

![Registro de datos del origen](../imagenes/07_registros_datos_origen.png)

### (3) Realizar un respaldo de seguridad

se genera un respaldo completo de la base de datos `biblioteca` mediante el poderosisimo `mariadb-dump`.
comando:

```bash
sudo mariadb-dump --databases biblioteca > respaldo_previo.sql
```

se comprueba que el archivo se creo correctamente utilizando `ls -lh`
 El respaldo generado tuvo un tamaño de 4.7 KB.

![Respaldo previo](../imagenes/08_respaldo_previo.png)

### (4) Exportar la base de datos

con el respaldo previo se exporta la base de datos `biblioteca` utilizando `mariadb-dump`. 
En este procedimiento no utilizamos la opción `--databases`, ya que necesitamos importar la información en una base de datos con un nombre diferente.

comando en terminal:

```bash
sudo mariadb-dump --single-transaction --routines --triggers --events biblioteca > biblioteca_migracion.sql
```

el archivo `biblioteca_migracion.sql` se creó correctamente. Su tamaño fue de 4.5 KB.

![Exportación de la base de datos](../imagenes/09_exportacion_biblioteca.png)

### (5) Crear la base de datos de destino

se crea una nueva base de datos llamada `biblioteca_nueva`, que será el destino de la migración.


```bash
sudo mariadb -e "CREATE DATABASE biblioteca_nueva;"
```

se verifica  su creación mediante el comando:

```bash
sudo mariadb -e "SHOW DATABASES LIKE 'biblioteca_nueva';"
```

La consulta mostró que la base de datos `biblioteca_nueva` existe correctamente.

![Creación de la base de datos destino](../imagenes/10_creacion_bd_destino.png)



### (6) Importar en la base de datos destino

se importa el archivo `biblioteca_migracion.sql` en la base de datos `biblioteca_nueva` mediante el siguiente comando:

```bash
sudo mariadb biblioteca_nueva < biblioteca_migracion.sql
```
para verificar los objetos existentes en la base de datos destino:

```bash
sudo mariadb -e "SHOW TABLES FROM biblioteca_nueva;"
```

como resultado se muestra las tablas `autores` y `libros`,y la vista `v_libros_autor`. confirma que los objetos fueron importados correctamente.

![Importación de la base de datos destino](../imagenes/11_importacion_biblioteca_nueva.png)

### (7) Validar la migración

#### Comparar conteos y checksum
se comparan la cantidad de registros de las tablas `autores` y `libros` en la base de datos destino.
se consulta sus valores de checksum para comprobar que coincidan con los obtenidos en la base de datos de origen.

Los resultados :

| Comprobación | Origen | Destino | ¿Coincide? |
|---|---:|---:|---|
| Filas en autores | 3 | 3 | Sí |
| Filas en libros | 4 | 4 | Sí |
| Checksum autores | 4192191419 | 4192191419 | Sí |
| Checksum libros | 1759993422 | 1759993422 | Sí |

 no encontramos diferencias en la cantidad de registros ni en los checksum de las tablas.

![Validación de conteos y checksum](../imagenes/12_validacion_conteos_checksum.png)

#### Verificar que la vista funciona
se consulta la vista `v_libros_autor` en la base de datos `biblioteca_nueva` para comprobar que se hubiera migrado correctamente con el siguiente comando:



```bash
sudo mariadb -e "SELECT * FROM biblioteca_nueva.v_libros_autor;"
```

 mostro los cuatro libros con sus respectivos años y autores, por lo que se comprueba que la vista funciona correctamente en la base de datos destino.

![Verificación de la vista en destino](../imagenes/13_verificacion_vista_destino.png)

#### Verificar la integridad referencial

clave foránea se conservo durante la migracion, y se compueba intentando insertar un libro con un `autor_id` que no existe en la tabla `autores`.

se ejecuta:

```bash
sudo mariadb -e "INSERT INTO biblioteca_nueva.libros (titulo, anio, autor_id) VALUES ('Prueba', 2020, 999);"
```

mostro el error `ERROR 1452`, indicando que no se puede agregar un registro que incumpla la restricción de clave foránea.

se comprueba  que la integridad referencial se conserva en la base de datos destino.

![Verificación de la clave foránea](../imagenes/14_verificacion_clave_foranea.png)

#### Verificar la estructura de la tabla

se consulta la definición de la tabla `libros` en la base de datos destino con el comando:

```bash
sudo mariadb -e "SHOW CREATE TABLE biblioteca_nueva.libros\G"
```

El resultado comprueba que se conservaron las columnas, la clave primaria y la restricción de clave foránea que relaciona `libros` con `autores`.

![Verificación de la estructura de libros](../imagenes/15_verificacion_estructura_libros.png)


## (8) Registrar los resultados
se registran los resultados de la base de datos de origen y en la base de datos destino.

| Comprobación | Origen | Destino | ¿Coincide? |
|---|---:|---:|---|
| Filas en `autores` | 3 | 3 | Sí |
| Filas en `libros` | 4 | 4 | Sí |
| Checksum `autores` | 4192191419 | 4192191419 | Sí |
| Checksum `libros` | 1759993422 | 1759993422 | Sí |
| Vista `v_libros_autor` funciona | Sí | Sí | Sí |
| Clave foránea activa | Sí | Sí | Sí |

Los resultados coinciden entre ambas bases de datos. la migración conservó los registros, la vista y la restricción de clave foránea.

## Conclusion

practicamos la buena practica para realizar la migración de una base de datos en MariaDB  Creamos una base de datos llamada `biblioteca` con sus respectivas tablas, registros y una vista. con su respectivo respaldo y se exporta la información para importarla en una nueva base de datos llamada `biblioteca_nueva`.

se realizan diferentes pruebas para comprobar que la migración se hizo correctamente. Verificando  la cantidad de registros y los valores de checksum coincidieran, que la vista funcionara y que la clave foránea conservara su función.

C