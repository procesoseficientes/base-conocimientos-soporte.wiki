-- [ENLACE DE REFERENCIA](https://procesoseficientes.freshdesk.com/a/tickets/51?lang=es)


/****** Script for SelectTopNRows command from SSMS  ******/ <br>

SELECT TOP (1000) * FROM [OP_WMS_FERCO].[FERCO].OP_WMS_INV_X_LICENSE WHERE LICENSE_ID = 5861148  AND BARCODE_ID = '0332270ST' --TLICENSE = 5915318, 5861148
<br>
SELECT TOP (1000) * FROM [OP_WMS_FERCO].[FERCO].OP_WMS_TRANS WHERE SOURCE_LOCATION = '1REC05' AND MATERIAL_CODE  = 'ferco/033227' --TARGET LOCATION : 1J0508B01
<br>
SELECT TOP (1000) * FROM [OP_WMS_FERCO].[FERCO].OP_WMS_LICENSES where CURRENT_LOCATION = '1J0508B01' and LICENSE_ID = 5915318
<br>




insert into OP_WMS_FERCO.FERCO.OP_WMS_INV_X_LICENSE ([LICENSE_ID], <br>
      ,[MATERIAL_ID ]<br>
      ,[MATERIAL_NAME] <br>
      ,[QTY] <br>
      ,[VOLUME_FACTOR] <br>
      ,[WEIGTH] <br>
      ,[SERIAL_NUMBER] <br>
      ,[COMMENTS] <br>
      ,[LAST_UPDATED] <br>
      ,[LAST_UPDATED_BY] <br>
      ,[BARCODE_ID] <br>
      ,[TERMS_OF_TRADE] <br>
      ,[STATUS] <br>
      ,[CREATED_DATE] <br>
      ,[DATE_EXPIRATION] <br>
      ,[BATCH] <br>
      ,[ENTERED_QTY] <br>
      ,[VIN] <br>
      ,[HANDLE_SERIAL] <br>
      ,[IS_EXTERNAL_INVENTORY]<br>
      ,[IS_BLOCKED]<br>
      ,[BLOCKED_STATUS]<br>
      ,[STATUS_ID]<br>
      ,[TONE_AND_CALIBER_ID]<br>
      ,[LOCKED_BY_INTERFACES]<br>
      ,[ENTERED_MEASUREMENT_UNIT]<br>
      ,[ENTERED_MEASUREMENT_UNIT_QTY]<br>
      ,[ENTERED_MEASUREMENT_UNIT_CONVERSION_FACTOR]<br>
      ,[CODE_SUPPLIER]<br>
      ,[NAME_SUPPLIER]<br>
      ,[IDLE]<br>
      ,[NUMBER_OF_COMPLETE_RELOCATIONS]<br>
      ,[NUMBER_OF_PARTIAL_RELOCATIONS]<br>
      ,[NUMBER_OF_PHYSICAL_COUNTS]<br>
      ,[PROJECT_ID]<br>
      ,[TOTAL_POSITION]<br>
      ,[IS_DISPATCH]) SELECT TOP (1000) [LICENSE_ID]<br>
      ,[MATERIAL_ID]<br>
      ,[MATERIAL_NAME]<br>
      ,100<br>
      ,[VOLUME_FACTOR]<br>
      ,[WEIGTH]<br>
      ,[SERIAL_NUMBER]<br>
      ,[COMMENTS]<br>
      ,getDate()<br>
      ,'Soporte_PE'<br>
      ,[BARCODE_ID]<br>
      ,[TERMS_OF_TRADE]<br>
      ,[STATUS]<br>
      ,[CREATED_DATE]<br>
      ,[DATE_EXPIRATION]<br>
      ,[BATCH]<br>
      ,100<br>
      ,[VIN]<br>
      ,[HANDLE_SERIAL]<br>
      ,[IS_EXTERNAL_INVENTORY]<br>
      ,[IS_BLOCKED]<br>
      ,[BLOCKED_STATUS]<br>
      ,[STATUS_ID]<br>
      ,[TONE_AND_CALIBER_ID]<br>
      ,[LOCKED_BY_INTERFACES]<br>
      ,[ENTERED_MEASUREMENT_UNIT]<br>
      ,100<br>
      ,[ENTERED_MEASUREMENT_UNIT_CONVERSION_FACTOR]<br>
      ,[CODE_SUPPLIER]<br>
      ,[NAME_SUPPLIER]<br>
      ,[IDLE]<br>
      ,[NUMBER_OF_COMPLETE_RELOCATIONS]<br>
      ,[NUMBER_OF_PARTIAL_RELOCATIONS]<br>
      ,[NUMBER_OF_PHYSICAL_COUNTS]<br>
      ,[PROJECT_ID]<br>
      ,[TOTAL_POSITION]<br>
      ,[IS_DISPATCH]<br>
FROM [OP_WMS_FERCO].[FERCO].OP_WMS_INV_X_LICENSE WHERE LICENSE_ID = 5861148  AND BARCODE_ID = '0332270ST'<br>
-- UPDATE [OP_WMS_FERCO].[FERCO].OP_WMS_INV_X_LICENSE SET LICENSE_ID = 5915318 WHERE LICENSE_ID = 5861148  AND PK_LINE = 6593843