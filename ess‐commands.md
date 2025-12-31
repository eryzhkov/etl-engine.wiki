# ESS Команды

Для запуска ETL-исполнения ESS отправляет следующую команду в очередь ess.control-queue:

```json
{
  "ewsId": "",
  "etlExecutionId": "",
  "etlConfiguration": {},
  "createdAt": ""
}
```

В ответ на эту команду ESS ожидает следующий ответ:

```json
{
  "ewsId": "",
  "response": "ACCEPTED|REJECTED",
  "reason": "",
  "createdAt": ""
}
```