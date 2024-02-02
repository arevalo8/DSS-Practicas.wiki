# Decisiones durante el transcurso del Hito 3

## Herramienta para la creación de un sistema de persistencia de datos
Necesitamos una herramienta que nos ayude en la implementación de una base de datos para la persistencia de los datos de la aplicación.
### Opciones consideradas
- [Estándar JDBC](https://www.oracle.com/es/database/technologies/jdbc-migration.html#:~:text=JDBC%20es%20el%20est%C3%A1ndar%20de,debe%20utilizar%20un%20controlador%20JDBC.)
- [Spring Data](https://spring.io/projects/spring-data)
### Decisión
Decidimos usar Spring Data, ya que ya estamos habituados al uso de Spring gracias a la elección de este en el Hito 2. Además, permite crear un sistema de persistencia de manera muy sencilla y con muy pocas líneas, gracias a las interfaces y anotaciones con las que se trabaja.

## Sistema de persistencia de datos
Necesitamos un sistema de persistencia para que los datos de la aplicación guardados en él sigan existiendo aunque se haya acabado la ejecución de la aplicación.
### Opciones consideradas
- H2
- [MySQL](https://www.mysql.com/)
- [MongoDB](https://www.mongodb.com/es)
### Decisión
Decidimos usar MySQL, puesto que tenía todo lo que necesitábamos y ya estábamos familiarizados con este tipo de base de datos al trabajar con ella en el pasado.

## Sistema de visualización y gestión de la base de datos
Necesitamos hacer uso de un programa que nos permita consultar y modificar el estado de la base de datos de la aplicación para las pruebas del sistema de persistencia de nuestra aplicación.
### Opciones consideradas
- [DBeaver](https://dbeaver.io/)
- [phpmyadmin(XAMPP)](https://www.apachefriends.org/es/index.html)
### Decisión
Decidimos usar XAMPP, de nuevo al haber trabajado con él con anterioridad. Lo usamos a través del XAMPP Control Panel v3.3.0.

## Clases con @Entity (Spring Data)
Necesitamos clases que representen a los componentes de la lógica de negocio de la aplicación que contenga las etiquetas de @Entity (y otras etiquetas de Spring Data).
### Opciones consideradas
- Clase de la lógica de negocio del core
- Nueva clase que tenga como atributo una instancia de la clase de la lógica de negocio
### Decisión
Decidimos utilizar directamente la clase del core. Puede que está decisión acople ligeramente una clase que deba ser totalmente independiente (el componente de la lógica de negocio del core), pero no causa dependencias adicionales ya que Spring Data usa JPA (Java Persistence API), que es parte de la especificación oficial de Java. Además, de esta manera nos ahorramos la creación de objetos adicionales y la lógica de conversión entre objetos.

## Ubicación de las clases de serialización y de envío de correos electrónicos
Necesitamos ubicar las clases que se corresponden con la serialización de objetos y con el envío de notificaciones a través de correo electrónico.
### Opciones consideradas
- Ubicar las clases de serialización en el paquete del Hito 2 (cli) y las clases de envío de correo electrónico en el paquete del Hito 3 (Api-REST).
- Ubicar las clase de serialización en un paquete aparte y las clases de envío de correo electrónico en otro paquete aparte.
### Decisión
Decidimos ubicar estas clases en paquetes aparte para mantener la coherencia en la lógica de los paquetes, ya que las clases de serialización no se corresponden directamente con las del cli, aunque pertenezcan al mismo hito. Lo mismo con la de envío de notificaciones. Esto hará que si en el futuro se hacen cambios que implican recompilar los paquetes del hito 2 o 3, como añadir comandos en la versión de cli de la aplicación o cambiar la manera en la que se almacenan los objetos en la base de datos, los usuarios que están usando la serialización o el envío de notificaciones sin usar el resto de features de los hitos 2 y 3 no tendrán que actualizar su versión de los paquetes que estén utilizando, lo que será más cómodo para ellos.

## Resolución de problema detectado en el hito 1
Necesitamos una resolución para el problema detectado en el hito 1 que dice así: "Métodos del tipo editXXXYYY, como por ejemplo editCaravanPricePerDay, hacen que la clase incumpla OCP".
### Opciones consideradas
- Eliminar los métodos antiguos y crear uno nuevo que satisfaga el principio OCP.
- Añadir un nuevo método que satisfaga el principio OCP y dejar los antiguos, pero como "obsoletos".
### Decisión
Decidimos dejar los métodos antiguos como "obsoletos". De esta manera las partes antiguas del sistema que los utilizan pueden seguir funcionando, pero a partir de ahora se debe usar el nuevo método T updateT(T aT) (siendo T el tipo del objeto de la lógica de negocio) para actualizar los valores de un objeto del sistema de persistencia con los del objeto que se le pasa como parámetro de entrada. El parámetro de salida representa al objeto con los nuevos valores, y es el idéntico al objeto que se ha pasado como parámetro de entrada.

## Herramienta para la creación de una api-REST
Necesitamos hacer uso de una librería o de alguna herramienta que nos ayude a crear el api-REST para nuestra aplicación.
### Opciones consideradas
- [JAX-RS: Java API for RESTful Web Services](https://www.ibm.com/docs/es/was/9.0.5?topic=applications-getting-started-jax-rs)
- [Spring Web](https://spring.io/projects/spring-ws)
### Decisión
Decidimos usar Spring Web, ya que ya estamos habituados al uso de Spring gracias a la elección de este en el Hito 2, y para la persistencia de datos. Además, permite crear un api-REST con muy pocas clases, y de manera muy versátil.

# Diagrama de clases del Hito 3

Si el enlace de la imagen no funciona, puede verla también en: https://drive.google.com/file/d/13ePj40plPFesub7yx1awQ7W5fFo4E4Kh/view?usp=sharing
![DiagramaDeClasesHito3-DSS23.drawio.png](https://github.com/Xiorad1412/-dss2022--2023-UCAravanas_Rent/blob/main/DiagramaDeClasesHito3-DSS23.drawio.png)
