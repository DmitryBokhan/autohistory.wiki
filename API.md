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

Важно! Ответ содержит token, который будет использоваться в дальнейших запросах к API для авторизации действий пользователя. Данный token регистрируется в БД и хранится до момента пока пользователь не выйдет из системы через метод **logout**. Один пользователь может иметь любое количество токенов, например для входа в систему с разных устройств. 

## Вход в систему пользователя (Login)
### Пример запроса
`$ curl http://autohistory.megajo.beget.tech/api/v1/login \`
`-H "Content-Type: application/json; charset=UTF-8" \`
`-d ' {`
`"email":"user@example.com",`
`"password":"1234567890",`
`}'`

### Пример ответа
`{`
    `"user": {`
        `"id": 11,`
        `"name": "UserName",`
        `"email": "user@example.com",`
        `"email_verified_at": null,`
        `"created_at": "2022-05-23T14:24:41.000000Z",`
        `"updated_at": "2022-05-23T14:25:59.000000Z"`
    `},`
    `"token": "18|v4mFUZP70bSNj8jHGyEHgR9LTZUB4bN6hRzHeVo7"`
`}`

## Выход из системы (Logout)
Для выхода из системы пользователя необходим токен выданный при регистрации или входе в систему.

### Пример запроса
`$ curl http://autohistory.megajo.beget.tech/api/v1/logout \`
`-H "Content-Type: application/json; charset=UTF-8" \`
`-H "Authorization:Bearer 18|v4mFUZP70bSNj8jHGyEHgR9LTZUB4bN6hRzHeVo7" \`

### Пример ответа
`{`
    `"message": "Вы покинули систему"`
`}`



