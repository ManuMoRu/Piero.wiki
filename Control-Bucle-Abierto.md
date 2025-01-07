# Simulación del sistema motor tipo rampa
Para poder implementar el bucle abierto, debemos de analizar la respuesta del sistema ante una entrada rampa, la cuál pasará por todos los valores de PWM que puede tener de entrada el motor. Veamos el modelo que vamos a emplear: <br /> <br />
![Modelo Rampa Motor](https://github.com/user-attachments/assets/7179f84a-94b9-462c-a392-72053c2a215f) <br /> <br />
Se trata de un modelo simple, que tiene como entrada una señal tipo rampa gracias al bloque signal editor:
![image](https://github.com/user-attachments/assets/3d30eb40-e9b4-4d79-90e4-7261acce2635) <br /> <br />
El propósito de esta señal es recorrer todos los posibles PWM del motor. No debemos olvidar la opción de interpolate data en la configuración del bloque, de lo contrario, solo veremos (al representarlo en el robot) por el scope los puntos que están marcados en la derecha, generando escalones a esas alturas.
<br /> <br />
En nuestro modelo, también encontramos sun subsistema llamado Sub_PierHW: <br /> <br />
![Bloque Sub_PieroHW](https://github.com/user-attachments/assets/9fe9d6eb-4359-4d30-b95c-ac89e574e553) <br /> <br />
La función de este bloque es dar un PWM a los motores y, a cambio, recibir de los encoders una medida en ticks y pasarla a m/s. El bloque de los motores fue explicado en la página   

