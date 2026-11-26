# Anexo: Investigación de  herramientas



**Práctica 2:** Migración de una base de datos en MariaDB

**Alumno:** José Eduardo Nápoles Sánchez

---


###  `--single-transaction`



opción de `mariadb-dump` que permite realizar una copia de seguridad utilizando una sola transacción.

y esto permite obtener una copia  de los datos durante el proceso de exportación, sin bloquear las tablas cuando se utilizan motores transaccionales como InnoDB.

ejemplo:

se utilizo al exportar la base de datos `biblioteca` mediante el comando `mariadb-dump`, para generar el archivo `biblioteca_migracion.sql`.

---

### `CHECKSUM TABLE`



Es una instrucción de MariaDB que permite obtener un valor de comprobación de una tabla. esto ayuda a comprobar si los datos de una tabla se conservaron correctamente al comparar los valores obtenidos entre dos bases de datos.


se utilixzo en practica para comparar los valores de checksum de las tablas `autores` y `libros` entre `biblioteca` y `biblioteca_nueva`. Los resultados coincidieron.

---



###  Vista (`VIEW`)



un objeto de MariaDB que permite consultar información mediante una instrucción SQL almacenada. esto facilita la consulta de información de una o varias tablas sin tener que escribir nuevamente toda la consulta.



