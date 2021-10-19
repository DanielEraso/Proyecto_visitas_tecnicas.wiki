### Opciones visitas técnicas
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Daniel Eraso - 15/10/2021 |
| Nombre | Opciones visitas técnicas |
| Descripción | El programa mostrara una ventana donde el usuario administrador podrá buscar    |
| Datos entrada| Nombre de usuario, Contraseña |
| Datos salida| N/A |
| Actor | Usuario administrador y técnico|
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup|  ![Mackup CU04](https://user-images.githubusercontent.com/90293648/137858619-5ccf3f15-58c1-4088-a9fc-8046ee36128b.png)
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita el nombre del usuario |  |
| 2. Digita la contraseña|  |
| 3. Hacer click sobre “Acceder”|4. Validar que los campos no estén vacíos|
| | 5.Validar si los datos son correctos |
| | 6. Persiste la información |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 5. Los datos no son correctos | 5.1. No digito correctamente |
|  | 5.2. Mensaje en pantalla "Datos incorrecto"|
|  | 5.3. Volver a ingresar usuario y contraseña|