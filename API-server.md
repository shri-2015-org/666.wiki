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

Имя события  | Параметры                       | Описание
-------------|---------------------------------|-------------------
newUser      | {User} user                     | Добавление нового пользователя
loginReq     | {String} uid                    | Запрос авторизации
loginRes     | {User} user                     | Ответ на запрос `loginReq`
sendMessage  | {Number} uid,<br> {String} text | Отправка сообщение
message      | {Message} message               | Подтверждение о доставке сообщения на сервер
getUser      | {User} user                     | Запрос на получение данных о другом пользователе
user         | {User} user                     | Ответ на запрос `getUser`
getRoomUsers |                                 | Запрос на получение списка всех пользователей в комнате
roomUsers    | {User[]} users                  | Ответ на запрос `getRoomUsers`

