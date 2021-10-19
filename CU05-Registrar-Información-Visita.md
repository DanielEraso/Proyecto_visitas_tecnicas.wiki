### Registrar información visita técnica
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Daniel Eraso - 15/10/2021 |
| Nombre | Registrar información visita técnica |
| Descripción | El programa tendrá una ventana donde el técnico que fue a realizar la cita podrá registrar la información de la visita, en la ventana aparecerá el nombre del técnico, hora de entrada, hora de salida, una lista de citas donde por medio de un ID el técnico podrá buscar la cita que atendió.  |
| Datos entrada| ID, campo de texto información de la visita |
| Datos salida| N/A |
| Actor | Usuario trabajador|
| Requerimiento  base  | RQ05|
| Precondiciones  | Tener una visita técnica asignada, haber atendido la visita técnica|
| Postcondiciones | N/A |
| Mockup| ![Makcup CU05](https://user-images.githubusercontent.com/90293648/137990507-bfd2d700-8da1-46be-9b7d-412fbb276d10.png) |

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