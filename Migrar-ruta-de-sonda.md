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






















































