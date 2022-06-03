# Примеры Запросов для работы с API

Протокол API: REST
Формат запроса и ответа – JSON
Кодировка символов – UTF-8

## Регистрация пользователя:
### Пример запроса:
`$ curl http://autohistory.megajo.beget.tech/api/v1/register \`
`-H "Content-Type: application/json; charset=UTF-8" \`
`-d ' {`
`"name":"UserName",`
`"email":"user@example.com",`
`"password":"1234567890",`
`"password_confirmation":"1234567890"`
`}'`

### Пример ответа:
`{`
    `"user": {`
        `"name": "UserName",`
        `"email": "user@example.com",`
        `"updated_at": "2022-06-03T07:10:33.000000Z",`
        `"created_at": "2022-06-03T07:10:33.000000Z",`
        `"id": 11`
    `},`
    `"token": "17|f6DGA3GkcNiRPMWwIifvZ8LQNEmuy4pBktA8AmWC"`
`}`

Важно! Ответ содержит token, который будет использоваться для запросов к API для авторизации действий пользователя. Данный token регистрируется в БД и хранится до момента, пока пользователь не выйдет из системы через метод **logout**. 



