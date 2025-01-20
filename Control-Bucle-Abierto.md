# Simulación del sistema motor tipo rampa
Para poder implementar el bucle abierto, debemos de analizar la respuesta del sistema ante una entrada rampa, la cuál pasará por todos los valores de PWM que puede tener de entrada el motor. Veamos el modelo que vamos a emplear: <br /> <br />
![Modelo Rampa Motor](https://github.com/user-attachments/assets/7179f84a-94b9-462c-a392-72053c2a215f) <br /> <br />
Se trata de un modelo simple, que tiene como entrada una señal tipo rampa gracias al bloque signal editor: <br /> <br />
![image](https://github.com/user-attachments/assets/3d30eb40-e9b4-4d79-90e4-7261acce2635) <br /> <br />
El propósito de esta señal es recorrer todos los posibles PWM del motor. No debemos olvidar la opción de interpolate data en la configuración del bloque, de lo contrario, solo veremos (al representarlo en el robot) por el scope los puntos que están marcados en la derecha, generando escalones a esas alturas.
<br /> 
En nuestro modelo, también encontramos sun subsistema llamado Sub_PierHW: <br /> <br />
![Bloque Sub_PieroHW](https://github.com/user-attachments/assets/9fe9d6eb-4359-4d30-b95c-ac89e574e553) <br /> <br />
La función de este bloque es dar un PWM a los motores y, a cambio, recibir de los encoders una medida en ticks y pasarla a m/s. El bloque de los motores fue explicado en la página [Piero Evita Paredes Simple](https://github.com/ManuMoRu/Piero/wiki/Evita-Paredes-Simple), sim embargo, el bloque Sub_EncoderVelocidad es nuevo: <br /> <br />
![image](https://github.com/user-attachments/assets/ac9450e8-e4e2-4400-a012-7c6fbcc8b372) <br /> <br />
El elemento que nos permite pasar de ticks a distancia es el bloque de ganancia. El valor 0.06 se corresponde con el diámetro de las ruedas y el 1496 se corresponde con los pulsos que miden los encoders al dar una vuelta completa. Para una estimación mas apropiada se ha ejecutado el programa con dos displays (uno para cada encoder) y se han dado 10 vueltas de forma manual para ver cual es su valor. Una vez obtenido se ha dividido entre 10 y se ha colocado en nuestro bloque. Ahora que tenemos la distancia, hemos colocado un bloque derivativo discreto que permite pasar de metros a metros por segundo (velocidad). Este bloque nos permite por tanto conocer la velocidad actual de nuestro robot. <br />
El resto de bloques del modelo rampa motor nos permite conversión de los datos a double y guardar estos datos en un workspace en tres columnas: una para el PWM  y dos para las velocidades que miden las ruedas para ese PWM asociado (una columna cada rueda). <br /> <br />
![image](https://github.com/user-attachments/assets/12267199-b07c-43f5-bbe1-ef81bcefb3cc)

# Control en Bucle Abierto
Con el cálculo del workspace, ya podemos configurar el modelo del Bucle Abierto: <br /> <br />
![Modelo BA](https://github.com/user-attachments/assets/835a9f58-6a51-447b-a49c-fb67ec3da227) <br /> <br />
El modelo es muy parecido al anterior, sin embargo, se implementará una velocidad constante a cada rueda para ver si es capaz de seguir la consigna a la salida y se añade el subsistema ControladorBA que se encargará de dar el PWM necesario a cada rueda según la velocidad que estemos buscando. <br /> <br />
![Imagen ControladorBA](https://github.com/user-attachments/assets/3d0ffa5c-740f-48a7-97ab-6335844f707a) <br /> <br />
El bloque es muy sencillo, consta de dos LUTS que reciben como entrada la velocidad que se quiere para cada rueda y a la salida nos da los PWM asociados. <br /> <br />
![imagen LUT](https://github.com/user-attachments/assets/50985638-3cdc-425b-a834-0ff8c39f839a)
Para formar estas rectas lineales se han usado los datos obtenidos del workspace mencionado anteriormente. A la LUT le introducimos los valores que estimemos suficentes para generar la progresión lineal de manera adecuada, en mi caso, he puesto los datos para cada 50 unidades de PWM, quedando 11 puntos para realizar la estimación.  



https://github.com/user-attachments/assets/c72f3982-9eda-47db-a84b-e36dc2a572b5





 

