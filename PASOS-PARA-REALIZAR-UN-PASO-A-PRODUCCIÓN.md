## 1. ¿Cómo realizar el paso a producción?
El paso a producción es cuando todas las funciones realizadas anteriormente en una ambiente de prueba están listas para cargarlas en el ambiente de producción, es decir, el usuario final.

### 1.1 [REALIZAR COMPARE DE LAS BASES DE DATOS](https://github.com/procesoseficientes/base-conocimientos-soporte/wiki/COMPARE-BASE-DE-DATOS)
Se realiza una comparación de la base de datos que se va a modificar y la base de datos del ambiente de prueba para verificar que archivos se pueden mantener y que archivos se pueden eliminar.

### 1.2 VERIFICACIÓN DE CHECKLIST
Realizar los pasos e ir atendiéndolos simultáneamente como se explica a continuación.
> Existen 3 maneras de llenar el checklist<br>
OK: Cuando el paso se realizó de manera exitosa.<br>
NO: Cuando el paso falló.<br>
N/A: Cuando no aplica.<br>

## 2. ¿Cómo completar los pasos del checklist?
---
Los pasos para realizar un paso a producción están descritos en el [CHECKLIST](https://procesoseficientescom.sharepoint.com/:x:/s/Documentacion/EUS8ytDeiQNMvRMQg5Ha60cB6vRFgztpdNSSA6t0bjcA6Q), los cuales se dividen en:

### 2.1 RESPONSABLE 
Identificar quien será el responsable de realizar el paso a producción.

### 2.2 FECHA
Asignar la fecha en la que se realizará el paso a producción.

### 2.3 LEER LAS HISTORIAS DEL RELEASE
Revisar las historias asignadas al release del paso a producción que se encuentran en el [JIRA](https://devprocesoseficientes.atlassian.net/projects/DES?selectedItem=com.atlassian.jira.jira-projects-plugin%3Arelease-page)

### 2.4 ¿SE HIZO REUNIÓN CON DESARROLLO?
Tener cuenta si se realizó una reunión con el equipo de desarrollo para validar los cambios realizados.

### 2.5 ENVIAR CORREO DE INICIO DE ACTIVIDAD <br>
Se enviará un correo al cliente para consultar si se puede dar inicio a la actividad.

      Buenas noches, [@Persona a quien se dirige]
 
      Los cambios que se van a efectuar son los siguientes:
      • [listado de cambios que se realizarán] (el listado de cambios

      Se estarían resolviendo los tickets:
      • [listado de tickets que se van a resolver]
  
      Y consultar si está hecho el BackUp por su parte,
 
      Quedamos atentos a su confirmación,
 
      Saludos.

### 2.6 ¿CORREO DE APROBACIÓN DEL CLIENTE?
Quedar a la espera para que el cliente envíe un correo aprobando el inicio de la actividad.

### 2.7 HORA DE INICIO PLANIFICADA
Hora en la que se acordó dar inicio a la actividad.

### 2.8 HORA DE INICIO
Colocar la hora en la que se inició la actividad(suele variar en ocasiones con el paso 1.6).

### 2.9 HORA DE FINALIZACIÓN
Colocar la hora en la que se finaliza toda la actividad.

### 2.10 DETENER SERVICIO
Consultar si es necesario detener los servicios de las aplicaciones para hacer el mantenimiento respectivo. 

### 2.11 EJECUTAR BACKUPS COMPONENTES
Realizar copia de seguridad de los archivos que se van a modificar.

### 2.12 BACKUP BD 
Realizar copia de seguridad de los archivos que se van a modificar de la base de datos.

### 2.13 ACTUALIZACIÓN BASE DE DATOS
Actualizar la base de datos utilizando la plataforma de [JENKINS](http://190.149.249.218:9999/login?from=%2F)

### 2.14 INSTALACIÓN BACK OFFICE
Consultar en las historias de [JIRA](https://devprocesoseficientes.atlassian.net/projects/DES?selectedItem=com.atlassian.jira.jira-projects-plugin%3Arelease-page) si es necesario la actualización de BackOffice.

### 2.15 INSTALACIÓN WEBSERVICE
Consultar en las historias de [JIRA](https://devprocesoseficientes.atlassian.net/projects/DES?selectedItem=com.atlassian.jira.jira-projects-plugin%3Arelease-page) si es necesario la actualización de Webservice.

### 2.16 INSTALACIÓN NODEJS
Consultar en las historias de [JIRA](https://devprocesoseficientes.atlassian.net/projects/DES?selectedItem=com.atlassian.jira.jira-projects-plugin%3Arelease-page) si es necesario la actualización de NodeJs.

### 2.17 SUBIR APK EN SERVIDOR
Verificar si hay release en el [GITHUB](https://github.com/procesoseficientes/swift-wms-android) de las aplicaciones y actualizarlas.

### 2.18 LEVANTAR SERVICIOS
Si en dado caso los servicios se detuvieron en el paso 1.10, iniciarlos nuevamente.

### 2.19 VALIDACIONES
Verificar internamente si los cambios que se realizaron fueron exitosos.

### 2.20 ENVIAR CORREO SOLICITANDO VALIDACIONES
Enviar correo que se finalizó la actividad y solicitando verificación sobre los cambios realizados al cliente.

      Buenas noches,

      Hemos finalizado la actividad, favor hacer las validaciones correspondientes,

      Cualquier duda o más información, estamos a la orden,

      Saludos.

### 2.21 RELEASED
En el release del [JIRA](https://devprocesoseficientes.atlassian.net/projects/DES?selectedItem=com.atlassian.jira.jira-projects-plugin%3Arelease-page) dar click en el botón PUBLICAR que se encuentra en la parte superior derecha.

### 2.22 APROBADO
Si las validaciones de los clientes fueron exitosas, el paso a producción fue aprobado.