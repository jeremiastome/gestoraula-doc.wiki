## Arquitectura de la aplicación

### Frontend

* Para el frontend utilizamos ReactJS. Esta biblioteca de JavaScript nos permite crear los distintos componentes para todas las interfaces de usuario.
* Para la comunicación con el servidos utilizamos la Fetch API la cual es soportada de manera nativa en la mayoría de navegadores modernos.

### Backend

* Para la creación de la API Rest usamos Java y Spring Boot. Utilizamos los Controllers de Curso, Alumno y Asistencia para las distintas solicitudes.
* Para la base de datos utilizamos una base relacional en Postgresql.
* Para la interacción con la base de datos utilizamos el módulo JPA Repository que nos permite definir las entidades persistentes. 


## Diagrama de la arquitectura (Crear cursos, registrar asistencias)

<br/>
![](https://github.com/jeremiastome/gestoraula-doc/blob/master/doc/Diagrama%20de%20arquitectura.jpg)

