## Dependencias
- Android Debug Bridge (adb) <br>
[ADB Android](https://developer.android.com/studio/releases/platform-tools)

## Instrucciones
Se necesita habilitar la opción del ADB que tiene incorporada BlueStacks.
 
![BlueStacksADB](https://github.com/procesoseficientes/base-conocimientos-soporte/blob/master/images/BlueStacks-ADB.png)

1. Al tener las configuraciones de debug en BlueStacks, entramos a cmd y desde ahí entramos a la carpeta de platform-tools <br>
(Ejemplo: cd C:\adb\platform-tools)<br>

2. Utilizamos el siguiente comando en CMD ( Adb connect 127.0.0.1:5555 ), al tener la conexión activa entra al navegador que uses y ingresa a la siguiente página. 

> Como nota, la página va a variar dependiendo del navegador que tengas, adjunto las direcciones de 3 navegadores distintos. <br>
> edge://inspect/#devices <br>
> chrome://inspect/#devices <br>
> opera://inspect/#divices <br>

3. Entra a BlueStacks, abre la aplicación y espera hasta que te aparezca la conexión y listo. 

