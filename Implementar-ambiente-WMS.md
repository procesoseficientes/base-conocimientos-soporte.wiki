### 1. Copiar y configurar instaladores de BO

Entramos a IIS(Internet Information Services) y agregamos un sitio nuevo, Con la ruta del BackOffice que vamos a levantar
---
### 2. Copiar y configurar instaladores de WebServices
---
Copiar el WebService al servidor que haremos la implementación
En el archivo Web.Config:
En la etiqueta <appSettings> modificar los valores para que apunten a la base de datos que utilizaremos
Modificar el valor de SAPBOAPI a la IP de SAP
En la etiqueta <applicationSettings> modificar las ips a la que se utilizará

### n. Copiar y configurar interfaz FERCO
---
En el archivo Web.config
En la etiqueta <connectionStrings> modificar las ips y los datos para la BD que utilizaremos
