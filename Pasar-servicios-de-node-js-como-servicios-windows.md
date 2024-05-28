1. Copiar la carpeta en el servidor https://github.com/procesoseficientes/Servicios-NodeJs-como-servicios-windows/tree/main/nssm-2.24
2. Agregar a la variable de entorno path si no al ejecutar el comando tendrán que poner todo el path
3. ejecutar el comando desde un powerShell como administrador
`nssm install 3pl-server-sv-0 "C:\Program Files (x86)\nodejs\node.exe" C:\Mobility\SV\3pl-server\src\server.js`

## Instalar el servicio con qckwinsvc
1. Instalar node en el servidor
2. Ejecutar en un cmd como admin `npm install qckwinsvc -g`
3. Ejecutar `qckwinsvc` y proporcionar los datos:
![image](https://github.com/procesoseficientes/base-conocimientos-soporte/assets/98624462/97c38e9d-202f-44fc-ab87-39aac3da3bec)
4. Entrar a la carpeta daemon que se crea al instalar el servicio y modificar el xml en la linea de working directory ya que por defecto se crea c:/usuario y queremos que el directorio sea la carpeta del backend
![image](https://github.com/procesoseficientes/base-conocimientos-soporte/assets/98624462/59ba0951-1ed6-4a01-aa3d-55b2aaab0dd8)
> Documentacion: https://www.npmjs.com/package/qckwinsvc

## Instalar el servicio con node-windows
1. Instalar node en el servidor
2. Ejecutar en un cmd como admin `npm install node-windows`
3. Ejecutar `npm link node-windows`
4. Crear un .js que dentro tenga la siguiente información editada para lo que querramos instalar:

```var Service = require('node-windows').Service;

// Create a new service object
var svc = new Service({
  name:'Node application as Windows Service',
  description: 'Node application as Windows Service',
  script: 'C:\\temp\\test.js'
});

// Listen for the "install" event, which indicates the
// process is available as a service.
svc.on('install',function(){
  svc.start();
});

svc.install();
```

5. Ejecutamos en una terminal `node install-windows-service.js` reemplazando install-windows-service.js por el nombre de tu archivo
6. Verificamos en servicios si se encuentra el servicio creado y lo levantamos
> Documentacion: https://dev.to/petereysermans/installing-a-node-js-application-as-a-windows-service-28j7

