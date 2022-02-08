***
# JOB
Un job es un conjunto de tareas que ejecuta el SQL Server Agent. Cada job puede ejecutar una o más tareas durante periodos de tiempo definidos.
***
## BASE DE DATOS: DIPROCOM
#### El Job de nombre _Diprocom_AssociatePolygon_ consta de 3 pasos que son:<br>
1. _ImportCostumer_: es un SP que importa clientes<br>
          `EXEC [SWIFT_INTERFACES].[DIPROCOM].[BULK_DATA_SP_IMPORT_CUSTOMER]`<br>
2. _GenerarListasDePrecio_: SP que genera los pricelist por ruta si no es intercompany<br>
          `EXEC [SWIFT_INTERFACES].[diprocom].[BULK_DATA_SP_GENERATE_PRICE_LIST_FOR_ROUTE]`<br>
3. _AssociateCustomersToPolygon_: SP que actualizara el campo POLYGON_ID de un cliente en base a su punto gps<br>
         ` EXEC [SWIFT_EXPRESS].[DIPROCOM].[SWIFT_SP_ASSOCIATE_CUSTOMER_TO_POLYGON]`

#### El Job de nombre _Diprocom_BulkData_ consta de 1 paso que es:<br>
1. _ImportData_: SP que administra la ejecucion del proceso del bulk data<br>
`EXEC [SWIFT_INTERFACES].[DIPROCOM].[BULK_DATA_SP_PROCESS]`<br>

#### El Job de nombre _Diprocom_BulkData_May_Qa_ consta de 1 paso que es:<br>
1. _ImportData_: SP que administra la ejecucion del proceso del bulk data<br>
`EXEC [SWIFT_INTERFACES_MAY_QA].[DIPROCOM].[BULK_DATA_SP_PROCESS]`<br>

#### El Job de nombre _Diprocom_GenerarInventarioPreventa_ consta de 2 pasos que son:<br>
1. _Inventario_: Se insertan los SKU para la preventa<br>
`EXEC [SWIFT_EXPRESS].[DIPROCOM].[SWIFT_SP_INSERT_IS_COMITED_PRESALE]`<br>
2. _preciosVentaDirecta_ SP que genera los pricelist por ruta si no es intercompany<br>
`EXEC [diprocom].[BULK_DATA_SP_GENERATE_PRICE_LIST_FOR_ROUTE]`<br>

#### El Job de nombre _Diprocom_GenerarInventarioPreventaQA_ consta de 1 paso que es:<br>
1. _Inventario_: Se insertan los SKU para la preventa<br>
`EXEC [SWIFT_EXPRESS_MAY_QA].[DIPROCOM].[SWIFT_SP_INSERT_IS_COMITED_PRESALE]`<br>

#### El Job de nombre _Diprocom_GenerarTareas_ consta de 4 pasos que son:<br>
1. _ActualizarSemana_: Actualiza la ultima semana visitada de las frecuencias<br>
`EXEC SWIFT_EXPRESS.DIPROCOM.SONDA_SP_CALCULATE_CURRENT_WEEK_PLAN`<br>
2. _OptimizarRuta_: SP que ordena la prioridad de la frecuencia en base de quien esta 
	mas cerca de la bodega y luego al cliente mas cercano<br>
`EXEC SWIFT_EXPRESS.DIPROCOM.SWIFT_SP_POLYGON_OPTIMIZE`<br>
3. _GenerarTareas_: Genera las tareas para el dia actual para todas las rutas o una<br>
`EXEC SWIFT_EXPRESS.DIPROCOM.SONDA_SP_GENERATE_ROUTE_PLAN`<br>
4. _GenerarListasDePrecio_: SP que genera los pricelist por ruta si no es intercompany<br>
`EXEC [SWIFT_INTERFACES].[diprocom].[BULK_DATA_SP_GENERATE_PRICE_LIST_FOR_ROUTE]`<br>

#### El Job de nombre _Diprocom_GenerarTareas_QA_ consta de 8 pasos que son:<br>
1. _ActualizarSemana_: SP que ordena la prioridad de la frecuencia en base de quien esta <br>
`EXEC SWIFT_EXPRESS_QA.DIPROCOM.SONDA_SP_CALCULATE_CURRENT_WEEK_PLAN`<br>
2. _OptimizarRuta_: Genera las tareas para el dia actual para todas las rutas o una<br>
`EXEC SWIFT_EXPRESS_QA.DIPROCOM.SWIFT_SP_POLYGON_OPTIMIZE`<br>
3. _GenerarTareas_: Genera las tareas para el dia actual para todas las rutas o una<br>
`EXEC SWIFT_EXPRESS_QA.DIPROCOM.SONDA_SP_GENERATE_ROUTE_PLAN`<br>
4. _GenerarListasDePrecio_: SP que genera los pricelist por ruta si no es intercompany<br>
`EXEC [SWIFT_INTERFACES_QA].[diprocom].[BULK_DATA_SP_GENERATE_PRICE_LIST_FOR_ROUTE]`<br>
5. _ActualizarSemanaMayoreoQa_: Actualiza la ultima semana visitada de las frecuencias<br>
`EXEC SWIFT_EXPRESS_MAY_QA.DIPROCOM.SONDA_SP_CALCULATE_CURRENT_WEEK_PLAN`<br>
6. _OptimizarRutaMayoreoQa_: SP que ordena la prioridad de la frecuencia en base de quien esta
		mas cerca de la bodega y luego al cliente mas cercano<br>
`EXEC SWIFT_EXPRESS_MAY_QA.DIPROCOM.SWIFT_SP_POLYGON_OPTIMIZE`<br>
7. _GenerarTareasMayoreoQa_: Genera las tareas para el dia actual para todas las rutas o una<br>
`EXEC SWIFT_EXPRESS_MAY_QA.DIPROCOM.SONDA_SP_GENERATE_ROUTE_PLAN`<br>
8. _GenerarListasDePrecioMayoreoQa_: SP que genera los pricelist por ruta si no es intercompany<br>
`EXEC [SWIFT_INTERFACES_MAY_QA].[diprocom].[BULK_DATA_SP_GENERATE_PRICE_LIST_FOR_ROUTE]`<br>

#### El Job de nombre _Diprocom_SynchronizeInfo_ consta de 4 pasos que son:<br>
1. _PostCustomers_: Inserta los clientes en DB Intermedia para SPC<br>
`EXEC [SWIFT_EXPRESS].[DIPROCOM].[SWIFT_SP_POST_CUSTOMER_NEW_TO_ERP`<br>
2. _CustomerChanges_: Inserta los Registros de Modificaciones de Clientes en la Base Intermedia de Diprocom<br>
`EXEC [SWIFT_EXPRESS].[DIPROCOM].[SWIFT_SP_POST_CUSTOMER_CHANGE_TO_ERP]`<br>
3. _PostInvoices_: Inserta las Facturas en DB de Interfaz para SPC<br>
`EXEC [SWIFT_EXPRESS].[DIPROCOM].[SWIFT_SP_POST_SALES_INVOICE_TO_ERP]`<br>
4. _PostSalesOrder_: Inserta los Pedidos en DB de Interfaz para SPC<br>
`EXEC [SWIFT_EXPRESS].[DIPROCOM].[SWIFT_SP_POST_SALES_ORDER_TO_ERP]`<br>

#### El Job de nombre _ESTADISTICAS_DE_VENTA_ consta de 1 paso que es:<br>
1. _Generar estadística_: Estadistica de Venta del dia por cliente<br>
`EXEC [DIPROCOM].[GET_STATISTIC_SALES_BY_CUSTOMER]`<br>

#### El Job de nombre _ESTADISTICAS_DE_VENTA_ consta de 1 paso que es:<br>
1. _Generar estadística_: Estadistica de Venta del dia por cliente<br>
`EXEC [DIPROCOM].[GET_STATISTIC_SALES_BY_CUSTOMER]`<br>

#### El Job de nombre _Full DB_ Backup.Subplan_1 consta de 1 paso que es:<br>
1. _Subplan_1_: Hace un BackUp de toda la base de datos<br>

#### El Job de nombre Mantenimiento consta de 1 paso que es:<br>
1. _Ejecucion_: PREGUNTAR A ALGUIEN<br>

#### El Job de nombre _SWIFT_SYNCRO_VENDEDORES_RUTA_ consta de 1 paso que es:<br>
1. _SWIFT_SYNCRO_VENDEDORES_RUTA_: Copiar reporte de tareas a las intermedias del cliente<br>
`EXEC [DIPROCOM].[SWIFT_SYNCRO_VENDEDORES_RUTA]`<br>

#### El Job de nombre _syspolicy_purge_history_ consta de 3 pasos que son:<br>
1. _Verify that automation is enabled._
```
 IF (msdb.dbo.fn_syspolicy_is_automation_enabled() != 1)
         BEGIN
             RAISERROR(34022, 16, 1)
         END
```
2. _Purge history._<br>
`EXEC msdb.dbo.sp_syspolicy_purge_history` <br>
3. Erase Phantom System Health Records.

```
if ('$(ESCAPE_SQUOTE(INST))' -eq 'MSSQLSERVER') {$a = '\DEFAULT'} ELSE {$a = ''};
(Get-Item SQLSERVER:\SQLPolicy\$(ESCAPE_NONE(SRVR))$a).EraseSystemHealthPhantomRecords()
```
***
## BASE DE DATOS: PACASA
#### El Job de nombre _BULK DATA_ consta de 1 paso que es:<br>
1. _BULK DATA_: SP que administra la ejecucion del proceso del bulk data<br>
`[PACASA].[BULK_DATA_SP_PROCESS]`<br>

#### El Job de nombre _FacturasVencidas_ consta de 1 paso que es:<br>
1. _importe_: SP que importa las facturas vencidas de los clientes<br>
`EXEC [PACASA].[SWIFT_SP_IMPORT_OVERDUE_INVOICE]`<br>

#### El Job de nombre _Generar InvPre_ consta de 1 paso que es:<br>
1. _CommitedInventory_: Se insertan los SKU para la preventa<br>
`EXEC [SWIFT_EXPRESS].[PACASA].[SWIFT_SP_INSERT_IS_COMITED_PRESALE]`<br>

#### El Job de nombre _GenerateTasks_ consta de 2 pasos que son:<br>
1. _Week Update_: Actualiza la ultima semana visitada de las frecuencias<br>
`EXEC [SWIFT_EXPRESS].[PACASA].[SONDA_SP_CALCULATE_CURRENT_WEEK_PLAN]`<br>
2. _Genera Tareas_: Genera las tareas para el dia actual para todas las rutas o una<br>
`EXEC [SWIFT_EXPRESS].[PACASA].[SONDA_SP_GENERATE_ROUTE_PLAN]`<br>

#### El Job de nombre _GoalStatisticsByTeam_ consta de 2 pasos que son:<br>
1. _Generate Sales Statistics By Team_: SP que proccesa la estadisticas de las ventas<br>
`EXEC [SWIFT_EXPRESS].[pacasa].[SWIFT_SP_INSERT_SALES_STATISTICS_BY_TEAM]`<br>
2. _Save Daily Sales By Seller_: Guarda el reporte de todas las venta sy preventas del dia en la tabla SWIFT_DAILY_GOAL_BY_SELLER<br>
`EXEC [SWIFT_EXPRESS].[pacasa].[SWIFT_SP_SAVE_DAILY_SALE_REPORT]`<br>

#### El Job de nombre _PROCESO DE ACUERDOS COMERCIALES_ consta de 1 paso que es:<br>
1. _PROCESO GENERAL_: SP que administra la ejecucion del proceso del bulk data<br>
`EXEC [PACASA].[BULK_DATA_SP_PROCESS]`<br>

#### El Job de nombre _SEND_SO_TO_NAV_ consta de 1 paso que es:<br>
1. _SEND_SO_TO_NAV_: SP que funge como interfaz para enviar la información de pedidos de venta de sonda hacia la funcionalidad<br>
de "EXPO" que utiliza pacasa para que el pedido se genere en NAV en forma de cotización <br>
`[PACASA].[SONDA_SP_PROCESS_SALES_ORDERS_TO_NAV]`<br>

#### El Job de nombre _syspolicy_purge_history_ consta de 3 pasos que son:<br>
1. _Verify that automation is enabled._<br>
```
IF (msdb.dbo.fn_syspolicy_is_automation_enabled() != 1)
        BEGIN
            RAISERROR(34022, 16, 1)
        END
```
2. _Purge history._<br>
`EXEC msdb.dbo.sp_syspolicy_purge_history`<br>
3. _Erase Phantom System Health Records._<br>
```
if ('$(ESCAPE_SQUOTE(INST))' -eq 'MSSQLSERVER') {$a = '\DEFAULT'} ELSE {$a = ''};
(Get-Item SQLSERVER:\SQLPolicy\$(ESCAPE_NONE(SRVR))$a).EraseSystemHealthPhantomRecords()
```
***
## BASE DE DATOS: ALZA 
#### El Job de nombre _AssociatePolygon_ consta de 2 pasos que son:<br>
1. _ImportCustomer_: SP que importa clientes<br>
`EXEC [SWIFT_INTERFACES].[SONDA].[BULK_DATA_SP_IMPORT_CUSTOMER]`<br>
2. _Associate_: SP que actualizara el campo POLYGON_ID de un cliente en base a su punto gps<br>
`EXEC [SWIFT_EXPRESS].[SONDA].[SWIFT_SP_ASSOCIATE_CUSTOMER_TO_POLYGON]`<br>

#### El Job de nombre _BulkDataImport_ consta de 1 paso que es:v
1. _Import_: SP que administra la ejecucion del proceso del bulk data<br>
`EXEC [SWIFT_INTERFACES].[SONDA].[BULK_DATA_SP_PROCESS]`<br>

#### El Job de nombre _CommitedInventory_ consta de 1 paso que es:<br>
1. _CommitedInventory_: Se insertar los SKU para la preventa<br>
`EXEC [SWIFT_EXPRESS].[SONDA].[SWIFT_SP_INSERT_IS_COMITED_PRESALE]`<br>

#### El Job de nombre _DeleteExpiredSessions_ consta de 1 paso que es:<br>
1. _DeleteSessions_: Borra las sesiones ya expiradas<br>
`EXEC [ASPState].[dbo].[DeleteExpiredSessions]`<br>

#### El Job de nombre _GenerateItemHistory_ consta de 1 paso que es:<br>
1. _GenerateItemHistory_: Genera el listado de productos y la cantidad de cada uno que fue solicitado en la ultima orden de venta por cada <br>
cliente en base a las tareas generadas para cada ruta y se almacena en la tabla SONDA_ITEM_HISTORY<br>
`EXEC [SWIFT_EXPRESS].[SONDA].[SONDA_SP_GENERATE_ITEM_HISTORY]`<br>

#### El Job de nombre _GenerateTasks_ consta de 2 pasos que son:<br>
1. _WeekUpdate_: Actualiza la ultima semana visitada de las frecuencias<br>
`exec [SWIFT_EXPRESS].[SONDA].[SONDA_SP_CALCULATE_CURRENT_WEEK_PLAN]`<br>
2. _GenerateTasks_: Genera las tareas para el dia actual para todas las rutas o una<br>
`exec [SWIFT_EXPRESS].[SONDA].[SONDA_SP_GENERATE_ROUTE_PLAN]`<br>

#### El Job de nombre _GetOverdueInvoices_ consta de 1 paso que es:<br>
1. _GetOverdueInvoices_: SP que importa las facturas vencidas de los clientes<br>
`EXEC [SWIFT_EXPRESS].[SONDA].[SWIFT_SP_IMPORT_OVERDUE_INVOICE]`<br>

#### El Job de nombre _GoalStatisticsByTeam_ consta de 2 pasos que son:<br>
1. _Generate Sales_: Statistics By Team SP que proccesa la estadisticas de las ventas<br>
`EXEC [SWIFT_EXPRESS].[SONDA].[SWIFT_SP_INSERT_SALES_STATISTICS_BY_TEAM]`<br>
2. _Save Daily Sales By Seller_: Guarda el reporte de todas las venta sy preventas del dia en la tabla SWIFT_DAILY_GOAL_BY_SELLER<br>
`EXEC [SWIFT_EXPRESS].[SONDA].[SWIFT_SP_SAVE_DAILY_SALE_REPORT]`<br>

#### El Job de nombre _KPI_ROUTE_ consta de 1 paso que es:<br>
1. _Gererate_kpi_: Genera la informacion del detalle de ventas con kpi<br>
`EXEC [SONDA].[SWIFT_SP_GET_SALES_DETAIL]`<br>

#### El Job de nombre _Respaldos Bases de Datos_ consta de 2 pasos que son:<br>
1. _Respaldo en Servidor Local 10.101.0.3_<br>
`Execute Reportes.dbo.Proc_GEN_RespaldosBases '\\10.101.0.3\Respaldos\'`<br>
2. _Respaldos en Servidor de Dominio._<br>
`Execute Reportes.dbo.Proc_GEN_RespaldosBases '\\192.168.6.10\Respaldos\'`<br>

#### El Job de nombre _SendSwiftDocsToERP_PRUEBAS_ consta de 3 pasos que son:<br>
1. _Sent Credit Memo_: Sp que trae el top 5 de los documentos de recepcion y envia a SAE<br>
`EXEC [SWIFT_INTERFACES_QA].[wms].[OP_WMS_SP_SENT_SAE_TOP5_CREDIT_MEMO_DOCUMENT] @OWNER = 'alza'; -- varchar(50)`<br>
2. _Sent Remision_: Sp que trae el top 5 de los documentos de recepcion y envia a SAE<br>
`EXEC [SWIFT_INTERFACES_QA].[wms].[OP_WMS_SP_SENT_SAE_TOP5_DEMAND_DOCUMENT] @OWNER = 'alza'; -- varchar(50)`<br>
3. _Sent Purchase Order Reception_: Sp que trae el top 5 de los documentos de recepcion y envia a SAE<br>
`EXEC [SWIFT_INTERFACES_QA].[wms].[OP_WMS_SP_SENT_SAE_TOP5_RECEPTION_DOCUMENT] @OWNER = 'ALZA_ALMACENADORA_HN'; -- varchar(50)`<br>

#### El Job de nombre _SendSwiftDocsToERP_ consta de 7 pasos que son:<br>
1. _Sent Credit Memo_: Sp que trae el top 5 de los documentos de recepcion y envia a SAE<br>
`EXEC [SWIFT_INTERFACES].[wms].[OP_WMS_SP_SENT_SAE_TOP5_CREDIT_MEMO_DOCUMENT] @OWNER = 'alza'; -- varchar(50)`<br>
2. _Sent Remision_: Sp que trae el top 5 de los documentos de recepcion y envia a SAE<br>
`EXEC [SWIFT_INTERFACES].[wms].[OP_WMS_SP_SENT_SAE_TOP5_DEMAND_DOCUMENT] @OWNER = 'alza'; -- varchar(50)`<br>
3. _Sent Purchase Order Reception_: Sp que trae el top 5 de los documentos de recepcion y envia a SAE<br>
`EXEC [SWIFT_INTERFACES].[wms].[OP_WMS_SP_SENT_SAE_TOP5_RECEPTION_DOCUMENT] @OWNER = 'ALZA_ALMACENADORA_HN'; -- varchar(50)`<br>
4. _Send transfer exit_: Sp que trae el top 5 de los documentos de transferencia (salida) de WMS<br>
`EXEC [SWIFT_INTERFACES].[wms].[OP_WMS_SP_SENT_SAE_TOP5_TRANSFER_DOCUMENT] @OWNER = 'ALZA'; -- varchar(50)`<br>
5. _Send transfer recepcio_:n Sp que trae el top 5 de los documentos de recepcion y envia a SAE<br>
```
EXEC [wms].[OP_WMS_SP_SENT_SAE_TOP5_RECEPTION_TRANSFER_DOCUMENT]
                @OWNER = 'ALZA'
```
6. _send general reception_: Sp que trae el top 5 de los documentos de recepcion y envia a SAE<br>
```
EXEC [wms].[OP_WMS_SP_SENT_SAE_TOP5_RECEPTION_GENERAL_DOCUMENT]
				@OWNER = 'ALZA'
```
7. _Send general exit_: Sp que trae el top 5 de los documentos de recepcion y envia a SAE<br>
```
EXEC [wms].[OP_WMS_SP_SENT_SAE_TOP5_PICKING_GENERAL_DOCUMENT]
				@OWNER = 'ALZA'
```
#### El Job de nombre _Swift3PLBulkDataImport_ consta de 1 paso que es:<br>
1. _Process_: SP que administra la ejecucion del proceso del bulk data<br>
`EXEC [OP_WMS_ALZA].[wms].[BULK_DATA_SP_PROCESS]`<br>

#### El Job de nombre _Swift3PLProcessDailyData_ consta de 1 paso que es:<br>
1. _Process._<br>
```
GO
EXEC [OP_WMS_ALZA].[wms].[OP_WMS_SP_PROCESS_IDLE] -- Sp que obtiene todo el inventario inactivo del dia anterior
GO

EXEC [OP_WMS_ALZA].[wms].[OP_WMS_SP_PROCESS_FOR_WAREHOUSE_INDICES] -- Sp que procesa todos los indices de las bodegas
GO

EXEC [OP_WMS_ALZA].[dbo].[DELETE_DISPATCH_LICENSE] @DAYS = -3 -- Sp que elimina las licencias de despacho
GO
```
#### El Job de nombre _SynchronizeInfo_ consta de 2 pasos que son:<br>
1. _PostSalesOrder_: Sp que realiza el envio de documentos de Venta (Pedidos) de SONDA a SAE <br>
`EXEC [SWIFT_INTERFACES].[SONDA].[SONDA_SP_SENT_SAE_SALES_ORDER_DOCUMENTS] @OWNER = 'SONDA'`<br>
2. _UpdateCustomersGPS_: Sp que realiza el envio de modificaciones de Clientes (GPS) de SONDA a SAE <br>
`EXEC [SWIFT_INTERFACES].[SONDA].[SONDA_SP_SENT_SAE_CUSTOMER_CHANGES] @OWNER = 'SONDA'`<br>

#### El Job de nombre _syspolicy_purge_history_ consta de 3 pasos que son:<br>
1. _Verify that automation is enabled._<br>
```
IF (msdb.dbo.fn_syspolicy_is_automation_enabled() != 1)
        BEGIN
            RAISERROR(34022, 16, 1)
        END
```
2. _Purge history._<br>
`EXEC msdb.dbo.sp_syspolicy_purge_history`<br>
3. _Erase Phantom System Health Records._<br>
```
if ('$(ESCAPE_SQUOTE(INST))' -eq 'MSSQLSERVER') {$a = '\DEFAULT'} ELSE {$a = ''};
(Get-Item SQLSERVER:\SQLPolicy\$(ESCAPE_NONE(SRVR))$a).EraseSystemHealthPhantomRecords()
```
***
## BASE DE DATOS: FERCO
#### El Job de nombre _BULK DATA_ consta de 1 paso que es:<br>
1. _Import_: SP que administra la ejecucion del proceso del bulk data<br>
`EXEC FERCO.BULK_DATA_SP_PROCESS`<br>

#### El Job de _nombre BULK DATA HN_ consta de 1 paso que es:<br>
1. _Import_: SP que administra la ejecucion del proceso del bulk data<br>
`EXEC FERCO.BULK_DATA_SP_PROCESS`<br>

#### El Job de nombre _BULK DATA SV HN_ consta de 1 paso que es:<br>
1. _Import_: SP que administra la ejecucion del proceso del bulk data<br>
`EXEC FERCO.BULK_DATA_SP_PROCESS`<br>

#### El Job de nombre _CDW_SRVWMSGTCWC_SRVWMSGTCWC_0 SV HN_ consta de 1 paso que es:<br>
1. `_CDW_SRVWMSGTCWC_SRVWMSGTCWC_0_Step`<br>

#### El Job de nombre _syspolicy_purge_history_ consta de 3 pasos que son:<br>
1. _Verify_: that automation is enabled.<br>
```
IF (msdb.dbo.fn_syspolicy_is_automation_enabled() != 1)
        BEGIN
            RAISERROR(34022, 16, 1)
        END
```
2. _Purge history._<br>
`EXEC msdb.dbo.sp_syspolicy_purge_history`<br>
3. _Erase Phantom System Health Records._<br>
```
if ('$(ESCAPE_SQUOTE(INST))' -eq 'MSSQLSERVER') {$a = '\DEFAULT'} ELSE {$a = ''};
(Get-Item SQLSERVER:\SQLPolicy\$(ESCAPE_NONE(SRVR))$a).EraseSystemHealthPhantomRecords()
```
###