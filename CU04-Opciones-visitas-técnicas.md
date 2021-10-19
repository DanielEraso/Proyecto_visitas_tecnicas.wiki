### Opciones visitas técnicas
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Daniel Eraso - 15/10/2021 |
| Nombre | Opciones visitas técnicas |
| Descripción | El programa mostrara una ventana donde el usuario administrador podrá buscar por medio del ID una visita técnica, esta tendrá 2 opciones la de editar la visita o la de cancelar. Si el usuario administrador le da en editar a la visita el programa lo llevara al RQ02 en el cual podrá hacer los cambios que diga el usuario a atender y si le da en cancelar visita el sistema la eliminara y mermara el contador de visitas disponibles |
| Datos entrada| ID |
| Datos salida| N/A |
| Actor | Usuario administrador|
| Requerimiento  base  | RQ04, RQ02|
| Precondiciones  | Que exista una visita técnica|
| Postcondiciones | N/A |
| Mockup|  ![Mackup CU04](https://user-images.githubusercontent.com/90293648/137859617-ce544590-55f4-4508-966d-6a074c4454e8.png)
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita el ID de la visita técnica|  |
| 2. Hacer click sobre “Editar visita” o “cancelar visita”|3. Si le da sobre el botón “Editar visita” lo llevara a la ventana de Registrar visita tecnica  |
| | 4. Si le da sobre el botón “Cancelar visita” eliminara la visita técnica del sistema |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. Los datos no son correctos | 1.1. No digito correctamente el ID de la visita por lo tanto no existe |
|  | 1.2. Mensaje en pantalla "La visita técnica no existe"|
|  | 1.3. Volver a ingresar el ID |
| 2. Los datos no son correctos para editar o cancelar una cita |2.1. No se selecciono ninguna visita técnica|
|  | 2.2. Mensaje en pantalla "No se selecciono ninguna visita técnica" |
|  | 2.3. Seleccionar una visita y volver a intentarlo|