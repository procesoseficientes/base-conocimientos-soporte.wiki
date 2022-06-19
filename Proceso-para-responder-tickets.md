### 1. Primer respuesta
---
Los mensajes de primer respuesta son necesarios para enterar al cliente de que su solicitud fue recibida, esta solicitudes pueden ser urgentes o de prioridad media, en este caso se responderían de esta manera.
> El saludo inicial se agrega dependiendo el tiempo actual<br> 
   -buen día<br>
   -buena tarde<br>
   -buena noche

- PRIORIDAD ALTA <br>

      Buen día [@Persona a quien se dirige],
      
      Hemos recibido su solicitud, en breve le estaremos informando cualquier avance por esta vía.


- PRIORIDAD MEDIA

      Buen día [@Persona a quien se dirige],

      Hemos recibido su solicitud, le estaremos informando cualquier avance por esta vía.

### 2. Investigación de incidencia
---
Al dar la primer respuesta al cliente se investiga sobre que pudo haber causado el error.
- SUB PASOS
> 1. Identificar el escenario de error<br>
> 2. Replicar el escenario de error<br>
> 3. Verificación de data y configuración<br>
> 4. Verificar si es una salida de un SP (Usar un TRACE)<br>
> 5. Identificar si es un problema del móvil (Inspect con adb)<br><br>

>  EN LOS CASOS QUE APLIQUEN <br><br>
>  Si no se identifica el problema, escalar a desarrollo con un ticket (Adjuntar evidencia: imágenes, capturas o videos, archivos de trace, captura de inspect en la pestaña del network y toda la información del ticket.)

- Al tener la solución y realizar la corrección
> se procede a responder al cliente
- Al tener bloqueos o abarcar temas fuera de nuestra comprensión 
> se pide el apoyo al encargado del área, al encargado del área de QA o al desarrollador en turno para agilizar el proceso
### 3. Responder al cliente
---
> Se dará únicamente la estructura base para responder los siguientes casos<br> 

- Al realizar algún cambio solicitado por el cliente<br>
> Se a realizado la modificación de clientes<br>
> Se a realizado la depuración de licencias<br>
> Se a realizado la actualización de estados <br>
> Se a regularizado la información de lo solicitado.<br>

      Buen día [@Persona a quien se dirige],
     
      Se a realizado [Explicación sobre modificación].

      Cualquier duda o mas información estamos a la orden. 

- Solución definitiva<br>

      Buen día [@Persona a quien se dirige],
      
      Hemos validado la información, la causa del problema se debía a [explicación]

      Para corregir el problema se [explicación de como se llego a la solución]

      [Adjuntar imágenes o videos]

      Actualmente la solución es [explicar si la solución es definitiva o parcial], [Seguimiento que se le dará]

      [Solicitar validaciones al cliente para verificar que el problema fue solucionado]

      [Solicitar ventana de tiempo para que los cambios realizados en QA sean pasados a Producción]

      Quedamos al pendiente de cualquier duda o información que necesite. 
      
- Traslado del caso a desarrollo<br>

      Buen día [@Persona a quien se dirige],
     
      Hemos trasladado su caso a desarrollo, al tener nosotros información se notificara sobre los avances.

- Solicitar información especifica sobre la incidencia<br>

      Buen día [@Persona a quien se dirige],

      Hemos recibido su solicitud, podría proveernos mas información sobre la incidencia por favor, quedo al pendiente.
 
- Solicitar apoyo para replicar el error con el cliente<br>

      Buen día [@Persona a quien se dirige],

      Se a realizado la investigación inicial sobre la incidencia y desearíamos tener mas información sobre lo sucedido, 
      
      de ser posible podríamos tener una reunión para aclarar distintos puntos sobre la incidencia.

      Quedo al pendiente, saludos.

- Pedir ventanas de tiempo para trasladar cambios a producción
  
      Buen día [@Persona a quien se dirige],

      [Explicación sobre las modificaciones realizadas], por lo que solicito una ventana de tiempo para actualizar la información en productivo. 

      Quedo al pendiente, saludos.

### 4. Escalar con desarrollo

- Agregar como nota privada el numero de tarea de diagnostico creada al equipo de QA. 
- Tarea debe ser asignada al sprint actual
- Tarea debe ser prioridad alta

