## La tarea de recepción se completo sin cantidad

* Buscamos por numero de tarea en la tabla `OP_WMS_TASK_LIST` para obtener el `TRANSFER_REQUEST_ID`
* Buscar en la tabla `OP_WMS_MANIFEST_HEADER` por el `TRANSFER_REQUEST_ID`
* Actualizamos el estado del manifiesto a **CREATED** para que puedan escanearlo de nuevo