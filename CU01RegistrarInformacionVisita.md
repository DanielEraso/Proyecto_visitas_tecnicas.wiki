### Registrar información visita técnica
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Daniel Eraso - 03/10/2021 |
| Nombre | Registrar información visita técnica |
| Descripción | El programa tendrá una ventana donde el técnico que fue a realizar la cita podrá registrar la información de la visita, en la ventana aparecerá el nombre del técnico, hora de entrada, hora de salida, una lista de citas donde por medio de un ID el técnico podrá buscar la cita que atendió.  |
| Datos entrada| ID, campo de texto información de la visita |
| Datos salida| N/A |
| Actor | Usuario trabajador|
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| Se llega haciendo click en el botón registrar viaje. ![Demo (1)](https://user-images.githubusercontent.com/54365595/115477272-32770b80-a209-11eb-8186-ea46ac5a2655.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita el ID |  |
| 2. Hacer click sobre botón "Buscar"| 3. Validar que la cita exista en la lista|
| 4. Hacer click sobre la cita | |
| 5. Escribir en el campo de texto lo que se realizo en la visita |  |
| 6. Hacer click sobre Guardar|  |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de almacenar|