# EWS Отчет о выполнении

EWS при выполнении ETL-исполнения отправляет по два отчета на каждую фазу для каждого набора данных.

При начале/конце фазы отправляется следующий отчет в очередь worker.report-queue:

```json
{
  "type": "phaseReport",
  "ewsId": "",
  "etlExecutionId": "",
  "dataStream": "",
  "phase": "EXTRACT|TRANSFORM|LOAD",
  "startedAt": "",
  "finishedAt": "",
  "stats": {
    "totalRowsIn":
    "totalRowsOut":
    "totalRowsFailed":
  }
}
```

Если EWS приступает к выполнению фазы, то свойство finishedAt не будет иметь значения, а в свойстве stats все показатели будут нулевыми.