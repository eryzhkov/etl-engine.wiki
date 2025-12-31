# ESS Команды

Для запуска ETL-исполнения ESS отправляет следующую команду в очередь ess.control-queue:

```json
{
  "type": "commandRequest",
  "ewsId": "",
  "etlExecutionId": "",
  "etlConfiguration": {},
  "createdAt": ""
}
```

В ответ на эту команду ESS ожидает следующий ответ в очереди worker.report-queue:

```json
{
  "type": "commandResponse",
  "ewsId": "",
  "response": "ACCEPTED|REJECTED",
  "reason": "",
  "createdAt": ""
}
```