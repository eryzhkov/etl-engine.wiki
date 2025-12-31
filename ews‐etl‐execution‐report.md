# EWS Отчет о выполнении

EWS при выполнении ETL-исполнения отправляет два отчета для каждого набора данных.

В начале/конце обработки набора данных отправляется следующий отчет в очередь worker.report-queue:

```json
{
  "type": "dataStreamReport",
  "ewsId": "",
  "etlExecutionId": "",
  "dataStream": "",
  "startedAt": "",
  "finishedAt": "",
  "stats": {
    "totalRowsIn":
    "totalRowsOut":
    "totalRowsFailed":
  }
}
```

Если EWS приступает к обработке набора данных, то свойство finishedAt будет иметь значение null, а в объекте stats все свойства будут нулевыми.