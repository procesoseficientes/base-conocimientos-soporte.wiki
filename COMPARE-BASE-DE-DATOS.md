## REALIZAR EL COMPARE DE LA BASE DE DATOS
El compare sirve para verificar los cambios que existen entre dos bases de datos.

*** 
### 1. Abrir VISUAL STUDIO 2019
### 2. Clonar el repositorio de la base de datos a comparar [ALZA](https://github.com/procesoseficientes/cicd-wms-bd), [ACSA Y DIPROCOM](https://github.com/procesoseficientes/cicd-sonda-bd).
### 3. Abrir la base de datos a comparar.
### 4. Luego de clonar el proyecto, se tiene que abrir la solución de CICDWmsBD.
### 5. Dar click derecho sobre la base de datos a comparar y seleccionar la opción _COMPARAR ESQUEMA_
### 6. Seleccionar la base de datos destino seleccionando base de datos, luego _seleccionar conexión_, luego en _examinar_, posteriormente en la opción de _Autenticación_ colocamos la opción __Autenticación de SQL Server_ y colocamos las credenciales de la base de datos destino.
### 7. Presionar el botón que indica _Comparar_ en la parte superior izquierda.
### 8. Se van comparando las modificaciones y verificando que cambio es necesario eliminar y que cambio es necesario mantener.