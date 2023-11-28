Estos endpoints devuelven la información sobre los tipos de datos que pueden conformar el evento.

#### Tipos de Evento

- Method: GET

- URL: {baseUrl}/masterTables/v1/**eventTypes**

- Devuelve lista de elementos (id, name)
  
  ```json
  [
      {
          "id": 2,
          "name": "Dentro de zona de riesgo"
      },
      {
          "id": 3,
          "name": "Salida de zona de riesgo"
      }
  ]
  ```

#### Tipos de Baliza

- Method: GET

- URL: {baseUrl}/masterTables/v1/**beaconTypes**

- Devuelve lista de elementos (id, name)
  
  ```json
  [
      {
          "id": 1,
          "name": "App"
      },
      {
          "id": 2,
          "name": "Baliza"
      }
  ]
  ```