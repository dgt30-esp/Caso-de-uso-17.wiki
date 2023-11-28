El evento es la parte principal de esta API de ingesta de datos. En este elemento es donde se va a enviar a la plataforma la información del evento generado por cada uno de los dispositivos en tiempo real.

- Method: POST

- URL: {baseUrl}/v1/**events**

- Body:
  
  ```json
  {
    "actionId": "CLI_100",
    "beaconId": "cff92179-dc0a-47da-bd9e-5e9c5b14d251",
    "beaconTypeId": "1",
    "timestamp": "{{$timestamp}}",
    "lon": -3.767109,
    "lat": 41.954368,
    "eventTypeId": "1",
    "hdop": "5" 
  }
  ```

 **\* = Campo requerido**
  
  - actionId * (texto): identificador único del evento
  
  - beaconId * (texto): identificador único de la baliza (por ejemplo, la MAC)
  
  - beaconTypeId * (número entero): identificador del tipo de baliza. Posibles valores en /beaconTypes. 1 = App, 2 = Baliza

  - timestamp * (fecha UTC): fecha y hora en formato UTC del momento en el que el evento se ha generado. Es necesario que sea de un máximo de 30 segundos de antiguedad con respecto a la hora UTC. La fecha debe finalizar con el caracter 'Z' que marca que está en UTC

  - lon * (número decimal): longitud de coordenadas de tipo WGS 84 donde se ha generado el evento
  
  - lat * (número decimal): latitud de coordenadas de tipo WGS 84 donde se ha generado el evento

  - evenTypeId * : identificador del tipo de evento. Posibles valores 2 = Dentro de zona de riesgo, 3 = Salida de zona de riesgo

  - hdop * (número entero): valor DOP para determinar la calidad de la información del GPS. Más información [aquí](https://en.wikipedia.org/wiki/Dilution_of_precision_(navigation))
