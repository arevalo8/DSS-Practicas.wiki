# Decisiones durante el transcurso del Hito 2

## Interfaz de usuario
Necesitamos elegir un sistema a través del cual se implementará la interfaz de usuario.
### Opciones consideradas:
- Utilidades básicas de entrada y salida de Java.
- Framework Spring Shell 
### Decisión
Decidimos usar Spring Shell ya que aunque su curva de aprendizaje sea mayor, pensamos que una vez aprendido nos será más fácil realizar el proyecto.

## Persistencia de datos
Tenemos que elegir la manera en la que nuestros datos serán guardados
### Opciones consideradas:
- Mediante ficheros en disco.
- Mediante la librería Jackson para persistir en ficheros JSON, CSV o XML.
- Mediante la serialización/deserialización binaria de Java (java.io.*)
### Decisión
Decidimos usar la serialización/deserialización binaria de java, tras probar la serialización de datos con los distintos métodos nos decantamos por esta ya que, dada su sencillez, nos parece la opción más correcta y cómoda para nuestro proyecto.

# Diagrama de clases del Hito 2

Si el enlace de la imagen no funciona, puede verla también en: https://drive.google.com/file/d/16jKySlkc8rNonAF5c0zS6PKZ9lS66Xc9/view?usp=sharing
![DiagramaDeClasesHito2-DSS23.draw](https://github.com/Xiorad1412/-dss2022--2023-UCAravanas_Rent/blob/main/DiagramaDeClasesHito2-DSS23.drawio.png)