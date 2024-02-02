# Decisiones durante el transcurso del Hito 1

## Reglas de negocio

Vamos a decidir las reglas del negocio relativas a políticas de precio, cancelaciones, reservas, daños y retrasos.

### Políticas de precios

 Cada caravana tendrá un precio distinto en función de su categoría, número de plazas, modelo, marca, etc.

### Políticas de cancelaciones

Las cancelaciones deberán realizarse con una antelación mínima de de 48 horas antes del día del Check-In. En caso contrario, no se devolverá el dinero de la reserva.

### Políticas de reservas

Los clientes podrán pagar el precio total de la reserva en diferentes plazos siempre y cuando se haya abonado el total antes de hacer el Check-In

### Políticas de daños

Se cobrarán las cantidades que los dependientes consideren oportunas.

### Políticas de retrasos

Se cobrará una serie de intereses (150€) por cada día de retraso como compensación por la demora. Tanto los daños como los retrasos deberán abonarse en 
el mismo momento en el que se realiza el Check-Out

### identificador

Necesitamos un identificador para cada una de nuestras clases de manera que siempre exista un atributo distintivo entre los distintos objetos
que la forman.

### Opciones consideradas
- [int id]
- [UUID id]

### Decisión

Decidimos usar el UUID id, debido a la unicidad que este nos aporta, siendo extremadamente improbable la repetición de estos.

### Dao

Para nuestro primer DAO elegimos como sistema de persistencia en memoria las listas, debido a su sencillez, nos parece el mejor método
para ir aprendiendo su funcionamiento y mejorar así el aprendizaje.

### Interfaz del sistema

Nuestras interfaces del sistema se encontrarán en las clases manager, las cuales harán uso de las diferentes implementaciones de DAO
para manejar los datos.

# Diagrama de clases del Hito 1

Si el enlace de la imagen no funciona, puede verla también en: https://drive.google.com/file/d/1XG-evUy-GxJHj-qSqEmyjsbItzp2ApPY/view?usp=sharing
![DiagramaDeClasesHito1-DSS23.png - d](https://github.com/Xiorad1412/-dss2022--2023-UCAravanas_Rent/blob/main/DiagramaDeClasesHito1-DSS23.drawio.png)

# Diagrama de secuencia del Hito 1

![DiagramaSecuenciaHito1.drawio.png](https://github.com/Xiorad1412/-dss2022--2023-UCAravanas_Rent/blob/main/DiagramaSecuenciaHito1.drawio.png)
