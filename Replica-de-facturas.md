***
## - TABLAS NECESARIAS PARA REALIZAR REPLICA 
1. Entrar a la tabla SONDA_SALES_ORDER_HEADER O SONDA_POS_INVOICE_HEADER 
> En estas tablas se muestra la información de los encabezados de las facturas que se han realizado en el día

2. Entrar a la tabla SWIFT_USER
> En esta tabla se muestra la información del usuario y las credenciales para poder entrar a la aplicación móvil para realizar la réplica de la factura.

3. Entrar a la tabla SWIFT_ROUTES
> en esta tabla se muestra las rutas disponibles en SONDA esta tabla nos ayudara para saber el código de la ruta, el código de ruta también se muestra en la factura a un lado del nombre del vendedor.

4. Entrar a la tabla SONDA_POS_RES_SAT
> En esta tabla se muestra el numero de documento actual, ruta a quien se asigna el rango de documentos que puede emitir y la vigencia de los mismos.

***
## - PASOS PARA REPLICA DE FACTURA
1. Entrar a la tabla **SONDA_SALES_ORDER_HEADER** o **SONDA_POS_INVOICE_HEADER** y realizar la consulta para mostrar las facturas realizadas de la fecha de la réplica agregando el código de la ruta que se ubica en la columna POS_TERMINAL para que sea más precisa la búsqueda. Después de haber realizado esta consulta se tiene que verificar si los números de las facturas no fueron afectados.
> Verificamos si el correlativo fue alterado este se mostraría de la siguiente forma, factura 100021 y factura 100023 

2. Para realizar la réplica de la factura 100022 nos dirigimos a la tabla **SONDA_POS_RES_SAT**, y se procede a modificar el campo **AUTH_CURRENT_DOC** al número de la factura que se va a realizar en este caso 100022.
> (*Guardar el número de factura que tenía este campo para que la secuencia no se vea afectada) cabe destacar que se tiene que hacer la modificación únicamente a la ruta que se realizara la réplica. (Para proceder con este paso se debe de desactivar el trigger llamado PREVENT_LOWER_DOCUMENT propio de la tabla SONDA_POS_RES_SAT para que se permita modificar la secuencia ya que si este no es deshabilitado no se realizara la actualización)