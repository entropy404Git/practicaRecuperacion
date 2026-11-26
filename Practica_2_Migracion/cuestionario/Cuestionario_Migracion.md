# Cuestionario: Migración de una base de datos en MariaDB


**Práctica 2:** Migración de una base de datos en MariaDB

**Alumno:** José Eduardo Nápoles Sánchez

---

## 1. ¿Por qué se hace un respaldo antes de migrar?

para que permita conservar una copia de seguridad de la base de datos original ya que si ocurre algún problema durante la migración podemos utilizar ese respaldo para recuperar la información y evitar perder los datos

## 2. ¿Para qué sirve la opción `--single-transaction`?

para realizar el respaldo dentro de una sola transacción y permitir obtener una copia de los datos sin bloquear las tablas durante el proceso,

## 3. ¿Qué diferencia hay entre exportar con y sin `--databases`?
- con `--databases` el archivo de respaldo incluye las instrucciones para crear y seleccionar la base de datos original
- sin `--databases`  se exportan los objetos y datos sin instrucciones para importarlos en una base de datos diferente como  con `biblioteca_nueva`

## 4. ¿Qué dos pruebas permiten confirmar que los datos migraron sin pérdidas?

1.- comparación de la cantidad de registros de las tablas 
2.- la comparación de sus valores de checksum entre la base de datos de origen y la de destino.

## 5. Si el destino estuviera en otro servidor, ¿qué paso adicional sería necesario?

copiar el archivo de exportación ejemplo:`biblioteca_migracion.sql` al servidor destino antes de importarlo utilizando `scp` para realizar esta transferencia.