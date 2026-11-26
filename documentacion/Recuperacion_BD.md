# INTITUTO TECNOLOGICO NACIONAL MILPA ALTA II
## Administración de Bases de Datos

# Práctica 1: Recuperación de una base de datos en MariaDB

**Alumno:** Jose Eduardo Napoles Sanchez

**Profesor:** Diego Alberto Bollas Paredes


---

## Introduccion:
En esta ocacion se realiza el proceso de respaldo y recuperación de una base de datos en MariaDB. Primero creamos una base de datos llamada tienda, agregamos algunos registros y generamos un respaldo utilizando mariadb-dump. Después simulamos la pérdida de información para comprobar cómo restaurar los datos desde el archivo SQL.

Y trabajamos con el registro binario (binlog), que nos permitE recuperar los cambios realizados despuEs del respaldo inicial. De esta manera, pudimos comprobar como recuperar la información de la base de datos y evitar la perdida de los registros agregados posteriormente

## Desarrollo

# Parte A. 

### (1) Crear la base de datos y los datos
utilizando el codigo que asigno en el manual creamos  la base de datos `tienda` y la tabla `clientes`. 
Se insertaron cinco registros y se comprobo mediante poderosisimo `SELECT COUNT(*)` 
que la tabla contiene 5 clientes.



![Creación de la base de datos y registros](../imagenes/04_creacion_bd_tabla_cliente.png)
### (2) Hacer el respaldo

Se realizó un respaldo lógico de la base de datos tienda utilizando
mariadb-dump desde la terminal con el siguiente comando


```bash
sudo mariadb-dump --databases tienda > tienda_backup.sql
ls -lh tienda_backup.sql
```

![Respaldo de la base de datos tienda](../imagenes/06_respaldo_tienda_sql.png)

### (3) Simular el desastre
En este paso eliminare la base de datos tienda. Ya tengo el respaldo tienda_backup.sql

Se simula un desastre mediante la eliminación accidental por error de personal de la base
de datos `tienda` utilizando DROP DATABASE.
con el `SOW DATABASES:` confirmo que se elimino

**Comando**

```sql
DROP DATABASE tienda;
SHOW DATABASES;
```
![Respaldo de la base de datos tienda](../imagenes/07_simulacion_desastre.png)

con esto verifico que ya no aparece `tienda`

### (4) Restaurar el respaldo
restaure el respaldo con el comando 
```bash
sudo mariadb < tienda_backup.sql
```
 para que lea las instrucciones sql guardadas en el respaldo

 ![Respaldo de la base de datos tienda](../imagenes/08_restauracion_respaldo.png)


## (5) Verificar la recuperación

ejecuto lo que indica el manual verificar que se recuperaron los datos completos y correctos con:

```bash
sudo mariadb -e "SELECT * FROM tienda.clientes;"
```

 ![Respaldo de la base de datos tienda](../imagenes/09_verificacion_recuperacion.png)



---

### Parte B. Recuperación de datos posteriores al respaldo con el binlog

#### Paso 1. Activar el binlog

configuramos el binlog entrando a nano con 
```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```
![REcuperacion de datos](../imagenes/10_configuracion_binlog.png)
agrego el `server_id=1`


![REcuperacion de datos](../imagenes/11_verificacion_binlog.png)
binlog activo ON


#### (2) Hacer un respaldo que guarde la posición del binlog


Se realizó un respaldo de la base de datos tienda utilizando
mariadb-dump y las opciones --flush-logs y --master-data=2.


```bash
sudo mariadb-dump --databases tienda --flush-logs --master-data=2 > tienda_pitr.sql
ls -lh tienda_pitr.sql
grep "CHANGE MASTER" tienda_pitr.sql
```

![REcuperacion de datos](../imagenes/12_respaldo_posicion_binlog.png)
localizando mariadb-bin.000010 y posicion: 389



#### (3) Agregar datos nuevos
Ahora agregare dos clientes despues de haber realizado el respaldo. Estos datos seran los que se van recuperar posteriorment

![REcuperacion de datos](../imagenes/13_insercion_datos_nuevos.png)
como resultado ya son 7 clientes 
Se consultó la fecha y hora del servidor mediante `SELECT NOW()`
para establecer el límite de recuperación.

**Hora registrada:** 2026-11-26 14:22:28

**Evidencia:**

![Hora de referencia](../imagenes/14_hora_referencia_binlog.png)

#### (4) Simular el error


Se simula un error mediante la eliminación de todos los registros
de la tabla clientes.


```sql
DELETE FROM clientes;
SELECT COUNT(*) FROM clientes;
```
![REcuperacion de datos](../imagenes/15_simulacion_error_delete.png)

#### (5) Restaurar el respaldo



Se restauró la base de datos tienda utilizando el respaldo
tienda_pitr.sql.



```bash
sudo mariadb < tienda_pitr.sql
```
![REcuperacion de datos](../imagenes/17_verificacion_respaldo_pitr.png)
en efectooo solo hay 5 registros pero ahorita recuperamos a los 2 perdidos :)

#### (6) Aplicar el binlog hasta antes del error
el paso más importante es recuperar a Pedro y Laura (ya que andan perdidos jajaja) 
seran importantes los datos que tenemos como:
**archivo binlog** mariadb-bin.000010
**posicion inicial** 389
**hora y fecha** 2026-11-26 14:22:28
![REcuperacion de datos](../imagenes/18_aplicacion_binlog.png)

![REcuperacion de datos](../imagenes/19_verificacion_recuperacion_binlog.png)
ufff" aqui estan los perdidos:) ya aparecen pedro y laura



Se aplicaron los cambios registrados en el archivo binlog
a partir de la posición guardada en el respaldo, utilizando
la hora registrada antes del error



```bash
sudo mariadb-binlog --start-position=389 --stop-datetime="2026-11-26 14:22:28" /var/lib/mysql/mariadb-bin.000010 | sudo mariadb
```



Se realizó una consulta a la tabla clientes para comprobar que los datos posteriores al respaldo se recuperaron correctamente.

**Comando utilizado para visualizar**

```bash
sudo mariadb -e "SELECT * FROM tienda.clientes;"
```

Se visualizaron correctamente los siete registros de la tabla clientes, incluyendo a Pedro Nunez y Laura Vega, quienes fueron agregados después del respaldo inicial.



---

## Conclusiones

esta practia me ayudo a comprender la importancia de la recuperacion de archivos y las diferentes formas de hacerse, teniendo en cuenta que en la practica diaria suceden muchos casos similares y debemos ejecutal lo que sea mas conveniente para la recuperacion de los datos