`-- HEADER`
`select top (500) * from [SAE70EMPRESA01].[dbo].[FACTR01] WHERE  CVE_DOC LIKE '%000001-08-00116326%'  order by FECHAELAB desc`

`-- DETAIL`
`select top (500) * from [SAE70EMPRESA01].[dbo].[PAR_FACTR01] WHERE  CVE_DOC LIKE '%000001-08-00116334%' `


* el parametro de CVE_DOC es el numero de referencia del documento (revisar en el wms)