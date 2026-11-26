# Anexo: Investigación de términos y herramientas

**Alumno:** Jose Eduardo Napoles Sanchez


**Práctica 1:** Recuperación de una base de datos en MariaDB

---

### `mariadb-dump`



Es una herramienta de MariaDB que permite generar copias de seguridad de bases de datos mediante la exportación de su estructura y sus datos en un archivo SQL.


sirve para crear respaldos que posteriormente pueden utilizarse para recuperar una base de datos.



La utilice para crear los archivos `tienda_backup.sql` y `tienda_pitr.sql`, que contienen la información de la base de datos `tienda`.

---

### Respaldo de una base de datos (Backup)



Es una copia de seguridad de una base de datos que permite conservar su información para recuperarla en caso de pérdida o daño.


Realice un respaldo de la base de datos `tienda` antes de simular la eliminación de su información.

---



---

###  Binlog (Binary Log)


Es un registro de MariaDB que almacena los cambios realizados en las bases de datos.

su funcion es para registrar las operaciones que modifican la información, permitiendo recuperar cambios realizados después de un respaldo.



---

### PITR (Point-in-Time Recovery)



Es un método de recuperación que permite restaurar una base de datos hasta un momento específico.

es para recuperar los cambios realizados después de un respaldo sin incluir las operaciones posteriores al momento que se desea recuperar.



utilice este procedimiento para recuperar los cinco clientes originales y los dos nuevos, evitando aplicar la operación `DELETE`.

---

