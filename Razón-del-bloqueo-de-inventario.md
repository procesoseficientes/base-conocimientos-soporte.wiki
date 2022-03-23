***
# Saber la razón del bloqueo de inventario.
El siguiente Query es para que nos muestre el por qué del bloqueo de inventario.
***

```
SELECT TOP 100000 tl.SERIAL_NUMBER,
tl.TASK_TYPE, 
tl.TASK_SUBTYPE, 
tl.IS_FROM_ERP, 
tl.ASSIGNED_DATE, 
tl.TASK_ASSIGNEDTO, 
rdh.ATTEMPTED_WITH_ERROR, 
rdh.IS_AUTHORIZED, 
rdh.TASK_ID, 
rdh.POSTED_RESPONSE, 
rdh.IS_POSTED_ERP,
CASE
WHEN rdh.IS_AUTHORIZED = 0 THEN 'No se autorizó por el usuario'
WHEN rdh.IS_AUTHORIZED = 1 AND ISNULL(rdh.POSTED_RESPONSE, '') = '' THEN 'Error de Interfaz'
ELSE 'Error en ERP'
END AS TIPO_DE_ERROR
FROM ferco.OP_WMS_TASK_LIST tl INNER JOIN 
ferco.OP_WMS_ERP_RECEPTION_DOCUMENT_HEADER rdh ON tl.SERIAL_NUMBER = rdh.TASK_ID  
WHERE tl.ASSIGNED_DATE BETWEEN '$FechaInicio' AND '$FechaFinal' AND TASK_TYPE = 'TAREA_RECEPCION'  
AND rdh.IS_POSTED_ERP <> 1 ORDER BY 1 DESC
```
#  Tipos de errores

###  1. Quantity falls into negative inventory
Este error indica que la cantidad solicitada del producto se excede de lo que hay en existencia.

### 2. One of the base documents has already been closed
Este error indica que se intenta utilizar un documento que ya fue cerrado por otra tarea.

### 3. Error al intentar crear la recepcion por motivo de: Recepcion 67506 no encontrada...
Este error nos indica que no se encontró la tarea de recepción.

### 4. Rate in row should have matched document rate
Este error indica que la moneda que intentamos utilizar, no coincide con la que tiene el documento.



