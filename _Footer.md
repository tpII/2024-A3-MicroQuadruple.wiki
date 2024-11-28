# Bitácora del Proyecto "A3 - Micro Quadruple 2024"
## Inicio del proyecto: Septiembre de 2024
## Equipo de trabajo: Leandro Gobbi y Martina Gonzalez

***

## Semana 1: Entrega del plan de proyecto 
## Fecha: 2/09/2024
### Descripción: 
Se entregó el plan de proyecto, donde se detallaron los objetivos, cronograma, componentes, y diseño preliminar del sistema. Se incluyó una propuesta inicial para la implementación del robot, especificando el uso de servomotores, un controlador PCA9685, y un sensor de inclinación SW520D para el control del centro de masa del robot.


***

## Semana 2: Revisión y análisis del proyecto previo
## Fecha: 9/09/2024
### Descripción: 
Se revisó el trabajo previo realizado por estudiantes anteriores, incluyendo el hardware ensamblado y el código implementado. Se identificaron problemas de estabilidad en el control del centro de masa del robot. Y se comenzó con la investigación de los componentes

***


## Semana 3: Pedido de materiales para el proyecto
## Fecha: 16/09/2024
### Descripción: 
Se realizó el pedido de materiales necesarios para continuar con el desarrollo del proyecto, incluyendo el sensor de inclinación SW520D, servomotores adicionales y componentes para la fuente de alimentación.
Se inició la planificación de las pruebas de los servomotores con el controlador PCA9685 para asegurar su correcta funcionalidad antes de la integración con el sistema de control remoto.


***


## Semana 4: Desarrollo del control remoto
## Fecha: 23/09/2024
### Descripción: 
Se implementó un sistema de control remoto mediante un Access Point, permitiendo que el robot sea controlado a través de una interfaz web desde cualquier dispositivo móvil o PC.

### Software desarrollado:
* Se creó el servidor web con ESPAsyncWebServer, que permite enviar comandos desde la interfaz web para controlar los servomotores.

### Bibliotecas utilizadas:
* Adafruit_PWMServoDriver para el control del PCA9685.
* ESPAsyncWebServer y ESPAsyncTCP para la comunicación web.

***


## Semana 5: Pruebas y ajustes finales
## Fecha: 30/9/2024
### Descripción: 
Se comenzó con el desarrollo del informe de avance.

### Problemas: 
Uno de los servomotores presentó fallos y no respondía a los comandos enviados desde la interfaz web.

### Planificación de las próximas semanas:
* Conexión del sensor SW520D al PCA9685.
* Configuración de un botón en el servidor web para recibir datos del sensor SW520D.
* Pruebas de carga de los servos para asegurar que no se queden atascados.

***

## Semana 6: Continuación
## Fecha: 7/10/2024
### Descripción:
Intercambiamos 2 de los servos que no funcionaban correctamente y además obtuvimos uno de repuesto. Se continuó con el desarrollo del proyecto, se conectó y testeo el sensor de nivel mostrando en la interfaz http cuando se detecta un nivel ante el cambio de inclinación del sensor.

### Problemas:
El sensor solo devuelve una señal que indica que se detectó un desnivel, pero además de eso no ofrece mucha información útil como por ejemplo cuantos grados de inclinación detectó.

### Pendiente:
* Pruebas de carga de los servos para asegurar que no se queden atascados.

***

## Semana 7: En proceso...
## Fecha: 14/10/2024
### Descripción:

### Problemas:

### Pendiente:

***

## Semana 8: 
## Fecha: 19/11/2024


![image](https://github.com/user-attachments/assets/f175506a-088d-4b49-bd74-62b747d34feb)


### Descripción:

### Problemas:

### Pendiente: