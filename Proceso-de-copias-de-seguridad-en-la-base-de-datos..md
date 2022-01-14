Es importante que antes de hacer un cambio en la base de datos realizar una copia de seguridad.

Existen distintas formas para proteger la integridad de la información y describiré algunas que puedas usar.

## 1. BEGIN TRANSACTION <br>

   El begin transaction sirve para que al momento de realizar una modificación esta pueda revertirse o aceptar el cambio realizado, la estructura es:<br>

      BEGIN TRANSACTION

         (QUERY)

      COMMIT
      ROLLBACK

   Commit se usa para aceptar los cambios, en cambio rollback se usar para revertir lo realizado.   

   Documentación Oficial ([Transact-SQL](https://docs.microsoft.com/en-us/sql/t-sql/language-elements/begin-transaction-transact-sql?view=sql-server-ver15))

## 2. Query para duplicación de tablas <br>

   Este método se utiliza para duplicar una tabla de la base de datos con todos sus datos, esto se usa para tener una copia de los datos al momento de realizar una modificación de los datos de la tabla.<br><br>
   Al realizar la consulta después del INTO agregas el nombre de la nueva tabla que vayas a crear y en el FROM de la tabla de la cual se vaya a duplicar. 

      SELECT * INTO [DIPROCOM].[SWIFT_POLYGON_BY_ROUTE_C1] FROM [DIPROCOM].[SWIFT_POLYGON_BY_ROUTE]

## 3. Copia de seguridad de la base de datos <br>