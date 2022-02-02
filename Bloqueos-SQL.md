## Identificar y eliminar bloqueos

Cuando el bloqueo persiste tenemos que verificar en nuestra base de datos qué procesos son los que causan el bloqueo.

Para ello usamos `exec sp_who` que nos muestra todos los procesos actuales. Todos los procesos que tengan un valor distinto de 0 en el campo blk son procesos que están bloqueados.

Tomamos el numero que aparece en blk y lo buscamos en el campo spid, al encontrar el proceso por el spid verificamos que éste tenga 0 en blk, de no ser así, seguimos buscando hasta encontrar el spid que tenga 0 en blk.

Al encontrar el spid que origina el bloqueo usamos `dbcc inputbuffer($spid)` para ver cuál es el proceso que esta ejecutando.

Luego de verificar el nombre del proceso y qué es lo que hace usamos `kill $spid` para detener el proceso y así eliminar el bloqueo.

Documentación Oficial ([Bloqueo de SQL Server](https://docs.microsoft.com/en-us/troubleshoot/sql/performance/understand-resolve-blocking))


