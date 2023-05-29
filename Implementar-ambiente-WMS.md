### Copiar y configurar instaladores de BO

-Entramos a IIS(Internet Information Services) y agregamos un sitio nuevo, Con la ruta del BackOffice que vamos a levantar.

-Modificar las direcciones IP del archivo WMSOnePlan_Client.exe.config.

-Verificar la base de datos a la que se va a conectar.

![image-20230525-195952 (1)](https://github.com/procesoseficientes/base-conocimientos-soporte/assets/132392761/a7fa1899-72f2-47ee-9c32-34d41985a732)



### Copiar y configurar instaladores de WebServices
---
Copiar el WebService al servidor que haremos la implementación

En el archivo Web.Config:

En la etiqueta <appSettings> modificar los valores para que apunten a la base de datos que utilizaremos

Modificar el valor de SAPBOAPI a la IP de SAP

En la etiqueta <applicationSettings> modificar las ips a la que se utilizará

![image-20230525-212015 (1)](https://github.com/procesoseficientes/base-conocimientos-soporte/assets/132392761/597a1235-2a6c-44f9-b081-3e20fb9dd507)


## Configurar servicio de Node.js

## Actualizar la tabla Domains en la BD

-Modificar la IP del server en la tabla.

![image-20230525-203327](https://github.com/procesoseficientes/base-conocimientos-soporte/assets/132392761/4a6110a3-b780-4270-84b1-7eb2b34278e7)

## Configurar linked Server a SAP - Referenciar a tabla SAP

-Modificar el puerto al de SAP en el archivo server.js.

![image-20230525-202333 (1)](https://github.com/procesoseficientes/base-conocimientos-soporte/assets/132392761/710365ef-aee2-4704-a6f3-853edea5cb31)

-Verificar los registros en la BD para hacer referencia a ellos.

-Modificar los puertos a SAP.

![image](https://github.com/procesoseficientes/base-conocimientos-soporte/assets/132392761/02bb35e8-5b44-4004-8ca4-4f0d39ec3b6d)



### Copiar y configurar interfaz FERCO
---

En el archivo Web.config

En la etiqueta <connectionStrings> modificar las ips y los datos para la BD que utilizaremos
