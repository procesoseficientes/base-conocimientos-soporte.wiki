## Crear el usuario

### 1. Buscar el usuario que se quiere agregar 
*** 
      SELECT * FROM [dbo].[SWIFT_USER]

### 2. Buscar la ruta que se le tiene que asignar al usuario
*** 
      SELECT FROM [SWIFT_EXPRESS].[DIPROCOM].[SWIFT_ROUTES]

### 3. Insertar el usuario 
Para ingresar el usuario hay un SP llamado: `[DIPROCOM].[SWIFT_SP_ADD_USER]`

      EXEC [DIPROCOM].[SWIFT_SP_ADD_USER](
	@LOGIN varchar(50)
	,@NAME_USER varchar(50)
	,@TYPE_USER varchar(50)
	,@PASSWORD varchar(50)
	,@ENTERPRISE varchar(50)
	,@IMAGE varchar(max)
	,@RELATED_SELLER varchar(50) = NULL	
	,@SELLER_ROUTE varchar(50) = NULL	
	,@USER_TYPE varchar(50)
	,@DEFAULT_WAREHOUSE varchar(50) = NULL	
	,@USER_ROLE numeric
	,@PRESALE_WAREHOUSE nvarchar(50) = NULL	
	,@ROUTE_RETURN_WAREHOUSE varchar(50) = NULL	
	,@USE_PACK_UNIT INT	= NULL	
	,@ZONE_ID INT = NULL	
	,@DISTRIBUTION_CENTER_ID INT = NULL
	,@CODE_PRICE_LIST VARCHAR(25) = NULL
	,@CHANNEL_ID varchar(10)
	,@USER_NAME varchar(50)

### 4. Insertar la ruta que para asignarle al usuario

      INSERT INTO [SWIFT_EXPRESS].[DIPROCOM].[SWIFT_ROUTES]
      VALUES(6364,56, 'Ruta 11',NULL, NULL,GETDATE(),'Poligonos',1,'GT','Guatemala',111,NULL)

### 5. Buscar el polígono para despues agregarlo

      SELECT * FROM [DIPROCOM].[SWIFT_POLYGON]

### 6. Insertar el Poligono
Para poder insertar una identidad debemos especificar los campos de la tabla y ejecutar antes de la inserción la instrucción: `SET IDENTITY_INSERT @SCHEMA.@TABLA ON` al terminar las inserciones ejecutar la misma instrucción con `OFF` en lugar de `ON` como se muestra en el QRY:

      SET IDENTITY_INSERT [DIPROCOM].[SWIFT_POLYGON] ON                                                                                             
       INSERT INTO [DIPROCOM].[SWIFT_POLYGON](
       [POLYGON_ID]
      ,[POLYGON_NAME]
      ,[POLYGON_DESCRIPTION]
      ,[COMMENT]
      ,[LAST_UPDATE_BY]
      ,[LAST_UPDATE_DATETIME]
      ,[POLYGON_ID_PARENT]
      ,[POLYGON_TYPE]
      ,[SUB_TYPE]
      ,[OPTIMIZE]
      ,[TYPE_TASK]
      ,[CODE_WAREHOUSE]
      ,[LAST_OPTIMIZATION]
      ,[AVAILABLE]
      ,[IS_MULTISELLER]) 
       VALUES(
               56,'Ruta 11','Puerto Cortes','','IT@DIPROCOM',GETDATE(),	26,'RUTA',NULL,	0,NULL,NULL,GETDATE(),0,0) 
        SET IDENTITY_INSERT [DIPROCOM].[SWIFT_POLYGON] OFF

### 6. Buscar los puntos del poligono para agregarlos a este

      SELECT * FROM [SWIFT_EXPRESS].[DIPROCOM].[SWIFT_POLYGON_POINT] WHERE POLYGON_ID = ???

### 7. Ejecutar Job para asociar poligono

Ejecutar por pasos el Job `[Diprocom_AssociatePolygon]`



## Copiar las frecuencias para generar tareas

### 1. Buscar las frecuencias de la ruta que se va a migrar
***
      SELECT * FROM @SCHEMA.SWIFT_FREQUENCY WHERE CODE_ROUTE = @CODE_ROUTE

### 2. Buscar los clientes asociados a las frecuencias de la ruta
***
      SELECT * FROM [@SCHEMA].[SWIFT_FREQUENCY_X_CUSTOMER] WHERE ID_FREQUENCY IN 
      (SELECT ID_FREQUENCY FROM @SCHEMA.SWIFT_FREQUENCY WHERE CODE_ROUTE = @CODE_ROUTE)

### 3. Insertar las frecuencias
***
Para poder insertar una identidad debemos especificar los campos de la tabla y ejecutar antes de la inserción la instrucción: `SET IDENTITY_INSERT @SCHEMA.@TABLA ON` al terminar las inserciones ejecutar la misma instrucción con `OFF` en lugar de `ON` <br>

      INSERT INTO @SCHEMA.SWIFT_FREQUENCY ([ID_FREQUENCY],[CODE_FREQUENCY],[SUNDAY],[MONDAY],[TUESDAY],[WEDNESDAY],[THURSDAY],[FRIDAY],[SATURDAY], 
      [FREQUENCY_WEEKS],[LAST_WEEK_VISITED],[LAST_UPDATED],[LAST_UPDATED_BY],[CODE_ROUTE],[TYPE_TASK],[REFERENCE_SOURCE],[POLYGON_ID],[IS_BY_POLIGON]) 
      VALUES (71, 'SALE230100100123', 0, 0, 0, 1, 0, 0, 1, 1, '2024-01-21', GETDATE(), 'IMPLEMENTACION', 23, 'PRE', 'BO', 23, 1)

### 4. Insertar los clientes asociados a las frecuencias de la ruta
***
      INSERT INTO @SCHEMA.SWIFT_FREQUENCY_X_CUSTOMER VALUES (314, '14397', 1, '2024-01-21')

### 5. Generar tareas
***
Si toda la información esta correctamente asociada ejecutar el SP: `[@SCHEMA].[SONDA_SP_GENERATE_ROUTE_PLAN]` <br>
Las tareas deben mostrarse en la tabla ``@SCHEMA.SONDA_ROUTE_PLAN``, en caso de no mostrarse debuggear el SP






















































