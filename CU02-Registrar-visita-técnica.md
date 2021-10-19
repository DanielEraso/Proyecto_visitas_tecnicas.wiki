### Registrar visita técnica
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Daniel Eraso - 15/10/2021 |
| Nombre | Registrar visita técnica |
| Descripción | Se mostrara una ventana donde el usuario administrador podrá registrar la visita técnica llenando los campos solicitados que son: Nombre, cedula, dirección, teléfono, descripción del problema, fecha y hora en que el técnico podrá realizar la visita. Después de llenar estos campos el usuario administrador podrá darle en el botón "Registrar cita" para que se guarde  |
| Datos entrada| Nombre, Dirección, teléfono, fecha, hora, descripción del problema|
| Datos salida| N/A |
| Actor | Usuario administrador|
| Requerimiento  base  | RQ02|
| Precondiciones  |El usuario tiene que acceder al programa y ser administrador|
| Postcondiciones | N/A |
| Mockup|  ![Mackup CU02](https://user-images.githubusercontent.com/90293648/137857778-36338821-e2f9-4f67-8a71-d0eca62b0d33.png)
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita el nombre|  |
| 2. Digita la dirección| |
| 3. Digita teléfono||
| 4. Digita hora  | |
| 5. Selecciona fecha de atención | |
| 6. Digita la descripción del problema| |
| 7. Hacer click sobre el botón "Registrar visita" | 8. Guarda la visita técnica |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 7. Faltan campos por rellenar  | 7.1. No digito algún campo de la ventana |
|  | 7.2. Mensaje en pantalla "Faltan datos por rellenar"|
|  | 7.3. Volver a revisar los datos de cada campo|