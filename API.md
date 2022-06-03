# Примеры Запросов для работы с API

Протокол API: REST
Формат запроса и ответа – JSON
Кодировка символов – UTF-8

## Регистрация пользователя:
$ curl http://autohistory.megajo.beget.tech/api/v1/register \
-H "Content-Type: application/json; charset=UTF-8" \
-d ' {
"name":"UserName",
"email":"user@example.com",
"password":"1234567890",
"password_confirmation":"1234567890"
}'


