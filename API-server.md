### Типы данных

```js
User: {
    // Идентификатор пользователя.
    uid: {Number},
    // Имя пользователя.
    name: {String},
    // Путь к аватару пользователя.
    avatar: {String},
}

Message: {
    // Идентификатор автора.
    uid: {Number},
    // Текст сообщения.
    text: {String},
    // Время, когда сообщение было доставлено на сервер.
    time: {Number},
} 
```

### События сокетов

Имя события  | Параметры                                 | Описание
-------------|-------------------------------------------|-------------------
newUser      | {User}&nbsp;user                          | Добавление нового пользователя
loginReq     | {String}&nbsp;uid                         | Запрос авторизации
loginRes     | {User}&nbsp;user                          | Ответ на запрос `loginReq`
sendMessage  | {Number}&nbsp;uid,<br> {String}&nbsp;text | Запрос на отправку сообщения
message      | {Message}&nbsp;message                    | Ответ на запрос `sendMessage`
getUser      | {User}&nbsp;user                          | Запрос на получение данных о другом пользователе
user         | {User}&nbsp;user                          | Ответ на запрос `getUser`
getRoomUsers |                                           | Запрос на получение списка всех пользователей в комнате
roomUsers    | {User[]}&nbsp;users                       | Ответ на запрос `getRoomUsers`
