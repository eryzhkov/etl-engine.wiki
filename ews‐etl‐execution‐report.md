# EWS Отчет о выполнении

EWS при выполнении ETL-исполнения отправляет два отчета для каждого набора данных.

При начале/конце обработки набора данных отправляется следующий отчет в очередь worker.report-queue:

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

Если EWS приступает к обработке набора данных, то свойство finishedAt не будет иметь значения, а в свойстве stats все показатели будут нулевыми.