# Simulación Pulso
Igual que para el bucle abierto, necesitaremos un modelo que nos permita obtener el comportamiento de los motores ante una entrada pulso: <br  /> <br />
![Imagen pulso](https://github.com/user-attachments/assets/fc404f13-ce5f-47ff-967a-651f5c40853f) <br /> <br />
Se he usado el bloque signal editor, el mismo que nos permitió la entrada en rampa, pero se ha quitado el interpolate data ya que no es necesario en este caso. El modelo es el siguiente: <br /> <br />
![Imagen Modelo PulsoMotores](https://github.com/user-attachments/assets/00e03f75-bfdc-4327-b024-b262ef33cb04) <br /> <br />
Vemos que el el mismo que el modelo RampaMotores mostrado en [Control en Bucle Abierto](https://github.com/ManuMoRu/Piero/wiki/Control-Bucle-Abierto) pero sustituyendo el tipo de señal como hemos comentado. 
# Control en Bucle Cerrado:
El modelo que usaremos será el siguiente: <br /> <br />
![Modelo BC](https://github.com/user-attachments/assets/e6ccc999-f240-4047-bcd5-2adfed6e7ae1) <br /> <br />
Se trata de un bucle cerrado típico de control, con su bloque de planta y su bloque de controlador, por ello, dividamos la explicación en estos dos bloques:
### Planta del Sistema: Piero
![Imagen Subsistema Piero](https://github.com/user-attachments/assets/644e5a9b-3f68-4a95-a5b4-9bb5c5f77892)
Tenemos dos opciones de planta, una será activada durante la simulación y otra para el hardware. Esta elección se permite con el variant source configurado de la siguiente manera: <br /> <br />
![Imagen configuración variant source](https://github.com/user-attachments/assets/9f706ecf-f669-44ca-b39c-dab39badd8ff)
Funciona de manera que el bloque seleccionará la entrada 1 en caso de que se simule (empleando el bloque de PieroModel) y 










