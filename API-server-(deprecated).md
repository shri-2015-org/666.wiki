#### Документ оставлен для истории. Актуальный API в репозитории в README.md :hamster: 

### Типы данных

```js
User: {
    // Идентификатор пользователя.
    uid: {String},
    // Имя пользователя.
    name: {String},
    // Путь к аватару пользователя.
    avatar: {String},
}

Message: {
    // Идентификатор сообщения.
    mid: {String},
    // Идентификатор автора.
    uid: {String},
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
readMessage  | {Message}&nbsp;message                    | Запрос на смену статуса сообщения на 'прочитано'`
messageRead  | {Message}&nbsp;message                    | Ответ на запрос `readMessage`
getUser      | {User}&nbsp;user                          | Запрос на получение данных о другом пользователе
user         | {User}&nbsp;user                          | Ответ на запрос `getUser`
getRoomUsers |                                           | Запрос на получение списка всех пользователей в комнате
roomUsers    | {User[]}&nbsp;users                       | Ответ на запрос `getRoomUsers`
