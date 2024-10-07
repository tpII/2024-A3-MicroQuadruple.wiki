# Bitácora del Proyecto "A3 - Micro Quadruple 2024"
## Inicio del proyecto: Septiembre de 2024
## Equipo de trabajo: Leandro Gobbi y Martina Gonzalez

***

Semana 1: Revisión y análisis del proyecto previo
Fecha: 10/09/2024
Descripción: Se revisó el trabajo previo realizado por estudiantes anteriores, incluyendo el hardware ensamblado y el código implementado. Se identificaron problemas de estabilidad en el control del centro de masa del robot.
Hardware probado:
Microcontrolador ESP8266
Controlador de servos PCA9685
Servomotores SG90 x12
Software: Se verificó el código de control básico de los servos y se comenzó a planificar la implementación de un sensor de inclinación para mejorar la estabilidad.
Próximos pasos: Implementar el sensor SW520D y realizar las pruebas necesarias.
Semana 2: Implementación del sensor de inclinación SW520D
Fecha: 17/09/2024
Descripción: Se integró el sensor de inclinación SW520D al robot y se verificó su funcionamiento. Se modificó el código para ajustar el centro de masa del robot en tiempo real basándose en los datos del sensor.
Hardware probado:
SW520D (sensor de inclinación)
Microcontrolador ESP8266
Problemas: Se detectaron dificultades al calibrar el sensor para obtener mediciones precisas, lo cual afectaba el control del centro de masa.
Solución: Se ajustaron los parámetros de medición del sensor en el código y se realizaron pruebas hasta obtener lecturas estables.
Próximos pasos: Integrar el sistema de control remoto mediante un punto de acceso Wi-Fi.
Semana 3: Desarrollo del control remoto
Fecha: 24/09/2024
Descripción: Se implementó un sistema de control remoto a través de un Access Point, permitiendo que el robot sea controlado mediante una interfaz web desde cualquier dispositivo móvil o PC.
Software desarrollado:
Código del servidor web con ESPAsyncWebServer.
Se incluyó el control de los servomotores y la visualización del estado del centro de masa en tiempo real.
Bibliotecas utilizadas:
Adafruit_PWMServoDriver para el control de los servos.
ESPAsyncWebServer y ESPAsyncTCP para la comunicación web.
Próximos pasos: Realizar pruebas de estabilidad y corrección en tiempo real del robot durante su desplazamiento.
Semana 4: Pruebas y ajustes finales
Fecha: 01/10/2024
Descripción: Se realizaron pruebas exhaustivas del sistema completo, verificando la capacidad del robot para corregir su centro de masa durante el movimiento. Se solucionaron problemas de comunicación entre el robot y la interfaz web.
Problemas: Durante las pruebas, uno de los servomotores presentó un fallo y no respondía a los comandos.
Solución: Se reinició el sistema y se realizaron ajustes en los límites de movimiento de los servomotores.
Próximos pasos: Finalizar la integración de todos los componentes y preparar la documentación para la entrega final.
Planificación de las próximas semanas:
Conexión del sensor SW520D al PCA9685.
Configuración de un botón en el servidor web para recibir datos del sensor SW520D.
Pruebas de carga de los servos para asegurar que no se queden atascados.
Requerimientos de consumo:
NodeMCU: 170 mA cuando está en pleno funcionamiento.
PCA9685 + servos: Los servos típicamente consumen alrededor de 500-900 mA dependiendo de la carga.
Sensor SW520D: Consume una cantidad mínima de corriente, inferior a 10 mA.
Bibliotecas utilizadas:
Adafruit_PWMServoDriver: Control del PCA9685.
ESPAsyncWebServer & ESPAsyncTCP: Para la comunicación del servidor web.
