# Cuestionario :) ;) 
## Recuperación de una base de datos en MariaDB

**Alumno:** Jose Eduardo Napoles Sanchez



**Práctica 1:** Recuperación de una base de datos en MariaDB

---
---



### 1. ¿Qué datos se habrían perdido si solo hubieras usado el respaldo de la Parte A?

 se hubieran perdio los datos que se agregaron despues del primer respaldo osea se hubiera perdido pedro nuñes y laura vega por que el respaldo inicial solo contenia a los registros ya existentes y en este caso eran 5 solamente 

### 2. ¿Para qué sirve la opción `--master-data=2`?

  para guardar dentro de archivo de respaldo la informacion del archivo binlog y su posicion para saber desde donde continuar aplicando los cambios posteriores al respaldo

### 3. ¿Por qué es necesario activar el binlog antes de que ocurra el error?

  si no esta activado antes del error el binlog no registra los cambios realizados en la base de datos y no tendremos registrados los cambios posteriores al respaldo que necesitamos recuperar

### 4. ¿Por qué se esperaron 5 segundos antes y después de anotar la hora?
 es mas que nada para que sea muy evidente el cambio ya que metemos la hora exacta para poder recuperar los cambios