### Acceder
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Daniel Eraso - 15/10/2021 |
| Nombre |Buscar visitas técnicas |
| Descripción | Los usuarios administradores y técnicos tendrán una ventana donde aparecerá una lista de visitas creadas donde los usuarios podrán buscar las visitas técnicas por medio de un Id   |
| Datos entrada| Id |
| Datos salida| Visita técnica |
| Actor | Usuario administrador y técnico|
| Requerimiento  base  | RQ07|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup|  ![Mackup2]()
## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita el Id de la visita |  |
| 2. Darle click en el botón buscar| Busca la visita técnica  |
| |3. Valida si la visita existe|
| |4. muestra la visita técnica |
| |  |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. Los datos no son correctos | 1.1. No digito correctamente |
|  | 1.2. Mensaje en pantalla "La visita no existe"|
|  | 1.3. Volver a ingresar el id|