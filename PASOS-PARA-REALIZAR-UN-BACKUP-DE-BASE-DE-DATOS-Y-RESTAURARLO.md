## 1. ¿Cómo realizar un BackUp de una base de datos?
El BackUp es una copia de seguridad de los datos realizada en un soporte de almacenamiento. Al hacer un BackUp, se crea una copia de seguridad de los datos a partir de la cual se pueden restaurar posteriormente en caso de pérdida.

## 1.1 Realizar un BackUp de una base de datos.
Para realizar el BackUp de una base de datos, nos dirigimos al servidor el cual necesitamos la copia de seguridad o bien, podríamos realizarlo desde nuestro escritorio en el Microsoft SQL Management Studio 18, conectándonos a las [credenciales](https://procesoseficientescom-my.sharepoint.com/personal/jonatan_p_procesoseficientes_com/_layouts/15/Doc.aspx?sourcedoc={ba198208-eeac-42fa-b482-3ae012455f0a}&action=edit&wd=target%28Inicio.one%7C74a54dc6-a65b-4c7f-b4fc-088a0d7895c5%2FBienvenida%7C97e4df80-5b49-4ed0-86ab-036b772311b3%2F%29&wdorigin=NavigationUrl) del servidor a trabajar.

## 1.2 Seleccionar la base de datos.
Una vez estemos conectados al servidor a trabajar, seleccionamos la base de datos y cuando la tengamos seleccionada:

**PRESIONAR CLICK DERECHO ➜ TASKS ➜ BACK UP**

## 1.3 Verificar la ruta de almacenamiento.
Nos aparecerá una ventana en donde nos da la ruta en donde se guardará el BackUp la cual podemos modificar el nombre, en la mayoría se coloca la fecha en la que se está trabajando para poder diferenciar del resto, también podemos remover la ruta o simplemente guardar por defecto y **presionamos OK para guardar El BackUp**:

![image](https://user-images.githubusercontent.com/113730976/210279299-09692868-dbce-4042-b476-86a9fcaeb45a.png)

## 1.4 Copiar el BackUp al servidor de Procesos Eficientes.
Cuando el BackUp esté realizado con éxito. Nos dirigimos a la ruta del servidor en el que estamos trabajando y buscamos el BackUp que acabamos de realizar. Una vez lo tengamos localizado comprimimos el archivo .bak para que sea menos pesado. Cuando esté comprimido copiamos el archivo .rar o .zip hacia el servidor físico de Procesos Eficientes en una carpeta que debemos crear con un nombre referente a los BackUps que trabajamos en el disco local C y descomprimimos el archivo.

## 2. ¿Cómo restaurar el BackUp de la base de datos?
El objetivo de una restauración completa de la base de datos es restaurar toda la base de datos. Durante el proceso de restauración, la base de datos completa se encuentra sin conexión.

## 2.1 Restaurar el BackUp
Para restaurar el BackUp que creamos anteriormente, lo podemos realizar desde nuestro escritorio iniciando el Microsoft SQL Management Studio 18, conectándonos a las [credenciales](https://procesoseficientescom-my.sharepoint.com/personal/jonatan_p_procesoseficientes_com/_layouts/15/Doc.aspx?sourcedoc={ba198208-eeac-42fa-b482-3ae012455f0a}&action=edit&wd=target%28Inicio.one%7C74a54dc6-a65b-4c7f-b4fc-088a0d7895c5%2FBienvenida%7C97e4df80-5b49-4ed0-86ab-036b772311b3%2F%29&wdorigin=NavigationUrl) del servidor en el que estamos trabajando. Cuando despleguemos la conexión en el SQL, nos aparecerá la carpeta **DATABASES** una vez la tengamos seleccionada:

**PRESIONAR CLICK DERECHO ➜ RESTORE DATABASE...**

Nos aparecerá una ventana en la cual nos solicita indicaciones para restaurar la base de datos que necesitemos.

* En la pestaña de **GENERAL**:

![image](https://user-images.githubusercontent.com/113730976/210281081-9833939e-9e16-476b-9b21-a7a99e91e944.png)

* Seleccionamos la opción **DEVICE** y presionamos en los tres puntos para buscar la ruta del BackUp:

![image](https://user-images.githubusercontent.com/113730976/210281132-6e813a4d-ea57-424d-b090-e0ac53c24e79.png)

* Presionamos **ADD** para agregar la ruta y el archivo .bak en donde está el BackUp que copiamos anteriormente en el servidor de Procesos Eficientes.

![image](https://user-images.githubusercontent.com/113730976/210281588-66dc5f8a-e4a7-4b45-b923-bed0e2f3933f.png)

* En el apartado de **DATABASE** seleccionamos la base de datos que le hicimos el BackUp y modificamos el nombre:

<img width="297" alt="image" src="https://user-images.githubusercontent.com/113730976/210281640-82322641-5b0f-40ba-9d7d-8d72f8ed1c44.png">

* En la pestaña de **OPTIONS**:

![image](https://user-images.githubusercontent.com/113730976/210281444-4d61fb06-393e-44a1-b41e-c53c4a1b5f19.png)

* Únicamente seleccionamos la primer opción:

![image](https://user-images.githubusercontent.com/113730976/210281480-f31af29c-1009-4ff5-ac2a-e4b3988cf778.png)

* Por último, presionamos el botón **OK** y comenzará la restauración hasta aparecer la ventana emergente indicando que se realizó la restauración con éxito, presionamos aceptar y ya habremos restaurado la base de datos que aparecerá en el **OBJECT EXPLORER** de la parte izquierda. 


