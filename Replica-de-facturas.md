***
# MÉTODO 1
##
En la tabla **POS_INVOICE_HEADER** verificamos todas las facturas con un `SELECT * FROM DIPROCOM.SONDA_POS_INVOICE_HEADER WHERE POSTED_DATETIME >= 'FECHA_ACTUAL' AND POSTED_BY = '$RUTA'`<br>
Verificamos dónde se interrumpe la secuencia en el número de factura.
#
En la tabla **INVOICE_LOG_EXISTS** agregamos lo siguiente a la consulta predeterminada,
`WHERE LOG_DATETIME >= 'FECHA_ACTUAL' and CODE_ROUTE = $CODE_ROUTE`

Abrimos un XML cualquiera pero preferiblemente que comience con **<Data><invoice><invoiceId>** para modificarlo y agregar los datos de nuestra factura.

Los datos que vamos a modificar en el XML son: <br>
```
<InvoiceId>$InvoiceId<InvoiceId>
<ClientId>$ClientId<ClientId>
<ClientName>$ClientName<ClientName>
<Gps>0,0<Gps>
<TotalAmount>$TotalAmount<TotalAmount>
<Image1>(Vacío)</Image1>
<CashAmount>$CashAmount<CashAmount>
<TaskId>$TaskId<TaskId>
```

Para encontrar el TaskId hacemos `SELECT * FROM DIPROCOM.SONDA_ROUTE_PLAN WHERE CODE_ROUTE = $CODE_ROUTE AND RELATED_CLIENT_CODE = $RELATED_CLIENT_CODE`
#
En `<InvoiceDetail>` Modificamos: <br>
```
<InvoiceId>$InvoiceId<InvoiceId>
<Sku>$Sku<Sku>
<SkuName>$SkuName<SkuName>
<Qty>$Qty<Qty>
<Price>$Price<Price>
<TotalLine>$TotalLine<TotalLine>
<ComboReference>$ComboReference</ComboReference>
```
#
Luego de modificar el XML lo copiamos completo y lo pegamos en el **@XML = '(PEGAR_AQUI)'** del siguiente procedimiento y lo ejecutamos. <br>
```
EXEC [DIPROCOM].[SONDA_SP_ADD_INVOICE_BY_XML]
		@XML = '',@JSON=''
```
#
Para verificar que todo se agregó correctamente hacemos las dos consultas juntas para ver que la información concuerde.
```
SELECT * FROM DIPROCOM.SONDA_POS_INVOICE_HEADER WHERE POSTED_DATETIME >= 'FECHA_ACTUAL' AND POSTED_BY = '$RUTA'
SELECT * FROM DIPROCOM.SONDA_POS_INVOICE_DETAIL WHERE ID = #ID AND INVOICE_ID = $INVOICE_ID 
```

Hacemos un `UPDATE DIPROCOM.SONDA_POS_INVOICE_HEADER SET IS_READY_TO_SEND = 1 WHERE POSTED_DATETIME >= 'FECHA_ACTUAL' AND POSTED_BY = '$RUTA' AND INVOICE_ID = $INVOICE_ID AND ID = $ID` para que esta factura se replique en el ERP.
##
Por ultimo buscamos el Job Sinchronizeinfo y lo ejecutamos.

Para verificar que se se ejecutó correctamente hacemos un `SELECT * FROM DIPROCOM.SONDA_POS_INVOICE_HEADER WHERE POSTED_DATETIME >= 'FECHA_ACTUAL' AND POSTED_BY = '$RUTA' AND INVOICE_ID = $INVOICE_ID AND ID = $ID`
Cuando la factura tenga datos en las columnas IS_POSTED y IS_POSTED_ERP esto quiere decir que la factura ya fue enviada a la base de datos intermedia.
***
# MÉTODO 2
## 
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
> (*Guardar el número de factura que tenía este campo para que la secuencia no se vea afectada) cabe destacar que se tiene que hacer la modificación únicamente a la ruta que se realizara la réplica. (Para proceder con este paso se debe de desactivar el trigger llamado PREVENT_LOWER_DOCUMENT propio de la tabla SONDA_POS_RES_SAT para que se permita modificar la secuencia ya que si este no es deshabilitado no se realizara la actualización de la información)

3. Seguido de cambiar el numero de la factura la cual queremos replicar iniciamos sesión en el APK de sonda con los datos de la ruta que se está solicitando la réplica, se busca al cliente y se realiza el pedido exactamente como se muestra en la factura proporcionada o los datos dados específicamente.
> Las credenciales para iniciar sesión en el APK se deben de buscar en la tabla **SWIFT_USER** (Paso 2 de tablas necesarias), cabe resaltar para que la factura se replique en la base de datos se tiene que tener conexión a internet además que la replica se estará mostrando dentro de los primeros 3 min y la replica de la misma en la base de datos intermedia se corre en 10 min (Verificar duración del JOB para envió de facturas).

4. Cuando el pedido realizado se muestre en la base de datos en la tabla SONDA_SALES_ORDER_HEADER O SONDA_POS_INVOICE_HEADER con el número de factura que le hemos asignado, actualizamos el campo IS_READY_TO_SEND a 1 para que esta factura se replique en el ERP. 
> El JOB para la sincronización de datos tarda 10 min en reenviar las facturas a la base de datos intermedia. 

5. Cuando la factura tenga datos en las columnas **IS_POSTED** y **IS_POSTED_ERP** esto quiere decir que la factura ya fue enviada a la base de datos intermedia.

6. Cambiar el correlativo en la tabla **SONDA_POS_RES_SAT** a la que estaba anteriormente para que esta siga el correlativo que llevaba con anterioridad en este caso el **AUTH_CURRENT_DOC** se actualizaría nuevamente a 100023, después de esto se debe de activar nueva mente el trigger **PREVENT_LOWER_DOCUMENT**.
> Recuerda habilitar el trigger nuevamente ya que este permite que las facturas tengan la asignación del numero del documento para que las facturas sigan su correlativo adecuadamente. 
***
<br>
 ¡¡ Listo, la factura ya está replicada en la base de datos intermedia, en la base de datos de sonda y el numero de la factura sigue su correlativo. !!