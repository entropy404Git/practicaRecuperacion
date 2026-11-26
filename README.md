# **practicaRecuperacion**


Práctica de Administración de Base de Datos sobre el respaldo y la recuperación de una base de datos utilizando MariaDB.

## Objetivo

Realizar copias de seguridad de una base de datos, simular la pérdida de información y aplicar procedimientos de recuperación mediante respaldos y registros binarios (binlog).

## Contenido del repositorio

| Carpeta o archivo | Descripción |
|---|---|
| `documentacion/` | Documentación del procedimiento realizado durante la práctica. |
| `cuestionario/` | Cuestionario con las respuestas sobre la recuperación de la base de datos. |
| `anexo/` | Investigación de términos y herramientas utilizados. |
| `imagenes/` | Capturas de pantalla que muestran el desarrollo de la práctica. |



## Práctica realizada

Se trabajó con una base de datos llamada `tienda`, que contiene una tabla de clientes.

Durante la actividad se realizaron las siguientes operaciones:

1. Creación de la base de datos y registro de clientes.
2. Generación de un respaldo mediante `mariadb-dump`.
3. Simulación de la eliminación de la base de datos.
4. Restauración mediante el archivo de respaldo.
5. Configuración y verificación del binlog.
6. Recuperación de los cambios realizados después del respaldo.
7. Verificación de los registros recuperados.

## Alumno

**José Eduardo Nápoles Sánchez**

## Materia:
 **Administración de Base de Datos**