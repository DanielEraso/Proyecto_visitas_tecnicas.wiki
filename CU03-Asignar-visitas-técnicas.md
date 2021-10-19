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
| Mockup|  ![Mackup CU03](https://user-images.githubusercontent.com/90293648/137858343-6ba23e85-6761-4b33-952f-407c7b674dff.png)
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Hacer click sobre un técnico disponible|  |
| 2. Hacer click sobre “Asignar visita”| 4. Selecciona un técnico disponible al azar |



## Excepciones

| Paso | Solución|
| -----| ---- |
| 4. No se pudo asignar la visita | 4.1. No se selecciono un técnico |
|  | 4.2. Mensaje en pantalla "No se selecciono un técnico"|
|  | 4.3. Seleccionar un técnico |