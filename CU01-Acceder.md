### Acceder
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Daniel Eraso - 15/10/2021 |
| Nombre | Acceder citas técnicas |
| Descripción | Los usuarios deben acceder con su nombre de usuario y contraseña respectivos y deberán darle click en el boton "acceder". Si los datos son correctos ingresara al sistema, de lo contrario aparecerá un mensaje "datos incorrectos" para que borre y vuelva a intentar el ingreso   |
| Datos entrada| Nombre de usuario, Contraseña |
| Datos salida| N/A |
| Actor | Usuario administrador y técnico|
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup|  ![Mackup2](https://user-images.githubusercontent.com/90293648/137650023-d85318cb-c889-4aef-a5f5-bb9c998ade02.png)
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