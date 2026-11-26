# Servicio SOAP de biblioteca

Servicio web SOAP para gestionar los usuarios, libros y préstamos de una biblioteca, con un cliente que lo prueba abriendo varias sesiones a la vez. Es la segunda parte de la asignatura; la primera fue la [API REST de biblioteca](https://github.com/RespinosaDev/api-biblioteca-sos).

Es una práctica de *Sistemas Orientados a Servicios* (3.º de Ingeniería Informática, UPM). La hicimos en un grupo de tres.

## Herramientas

Java, Apache Axis2 1.6.2, Tomcat, WSDL y Ant.

## Cómo funciona

El código base se generó a partir del WSDL con `wsdl2java` y encima se programó la lógica. Cada cliente tiene su propia sesión, mientras que el catálogo y los préstamos son compartidos entre todos. El alta de usuarios y los logins se delegan en un servicio de autenticación aparte. Ese servicio era de la asignatura y ya no existe, así que el repositorio incluye una versión simulada.

## Requisitos

- JDK 8 o superior
- Apache Ant
- Axis2 1.6.2 y Tomcat con la aplicación web de Axis2

## Resultados

El cliente de prueba abre cinco sesiones a la vez y pasa sus 59 comprobaciones (permisos, sesiones, préstamos y bajas) sobre Tomcat 9.
