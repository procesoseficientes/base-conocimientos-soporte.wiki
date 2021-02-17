1. El campo IS_CANCELED de la tarea se tiene que poner en 1. 
* (Esto para que desaparezca de la vista del administrador de tareas)
* (Se actualiza en OP_WMS_TASK_LIST Utilizando el número de la tarea)

2. Ver de que licencias saco los materiales con el Query: `SELECT * FROM FERCO.[OP_WMS_TASK_LIST] where WAVE_PICKING_ID = 'No.Tarea'`

3. Sabiendo de que licencias saco el material ver la cantidad que se saco con el Query : `SELECT * FROM [OP_WMS_FERCO].[FERCO].OP_WMS_TRANS WHERE 
LICENSE_ID = '(No.Licencia que se vio en el query anterior)'` (Hay que ver por cada licencia que se utilizo)

4. Actualizar a las licencias las cantidades que fueron removidas. (Al campo QTY en la tabla OP_WMS_INV_X_LICENSE)
