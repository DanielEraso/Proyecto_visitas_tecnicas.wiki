### Asignar visitas técnicas
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Daniel Eraso - 15/10/2021 |
| Nombre | Asignar visita técnica|
| Descripción | El  programa tendrá una ventana donde el usuario administrador podrá seleccionar un técnico que aparece en la lista y podrá asignarle al azar una visita técnica. |
| Datos entrada| N/A |
| Datos salida| N/A |
| Actor | Usuario administrador|
| Requerimiento  base  | RQ03|
| Precondiciones  | Tiene que existir una cita técnica y técnico disponibles|
| Postcondiciones | N/A |
| Mockup|  ![Mackup CU03](https://user-images.githubusercontent.com/90293648/137835808-9f901043-bd28-414d-bdbd-17eb5f581a32.png)
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Hacer click sobre un técnico disponible|  |
| 2. Hacer click sobre “Asignar cita”|  |
| 3. Hacer click sobre “Asignar cita”| 4. Selecciona un técnico disponible al azar |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 5. Los datos no son correctos | 5.1. No digito correctamente |
|  | 5.2. Mensaje en pantalla "Datos incorrecto"|
|  | 5.3. Volver a ingresar usuario y contraseña|