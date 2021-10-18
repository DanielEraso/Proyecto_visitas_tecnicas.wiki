### Acceder
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Daniel Eraso - 15/10/2021 |
| Nombre | Acceso citas técnicas |
| Descripción | Los usuarios deben acceder con su nombre de usuario y contraseña respectivos y deberán darle click en el boton "acceder". Si los datos son correctos ingresara al sistema, de lo contrario aparecerá un mensaje "datos incorrectos" para que borre y vuelva a intentar el ingreso   |
| Datos entrada| Nombre de usuario, Contraseña |
| Datos salida| N/A |
| Actor | Usuario administrador y técnico|
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| Se llega haciendo click en el botón registrar viaje. ![Mackup2](https://user-images.githubusercontent.com/90293648/137649910-a30dc669-0c86-48a9-a230-175d7d4cb885.PNG)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los datos |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que las fechas sean mayores a hoy|
| | 5. Persistir la información, y devolver mensaje de éxito |
| | 6. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de almacenar|