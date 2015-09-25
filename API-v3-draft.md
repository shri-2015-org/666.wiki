
# API :smirk_cat:
 Описание взаимодействия клиентов и сервера.
 
Обозначения:
* :white_check_mark: -- Поддержка есть
* :no_entry_sign: -- Поддержки нет
* :exclamation: -- Есть какая-то проблема (должно быть описание)

## `roomcast`
Сообщения, приходящие от сервера всем в комнате. Имена socket.io событий нужно начинать с `roomcast:`

Пример: `roomcast:message`.

#### `message`
Пришло новое сообщение. 

Данные:
```
{
	text: string,
	roomID: string,
	userID: string,
}
```  

Поддержка клиентом | Поддержка сервером
--- | ---
:no_entry_sign: | :no_entry_sign:  

#### `joinUser`
Зашел новый пользователь.

Данные:
```
{
	roomID: string,
	userID: string,
	avatar: string,
	nick: string
}
```  

Поддержка клиентом | Поддержка сервером
--- | ---
:no_entry_sign: | :no_entry_sign:  

## `exchange`

Пары запрос-ответ. Клиент делает запрос, сервер отвечает только ему.
Имена socket.io событий нужно начинать с `client-request:` для запросов, `server-reply:` для ответов.

Пример: `client-request:joinRoom`.

#### `joinRoom`
* Я хотел бы присоединиться к комнате X.
* Да, пожалуйста. Вас там будут знать как Y.

Данные запроса:
```
{
	roomID: string,
}  
```
 
Данные ответа: 
```
{
	status: [ 'OK' | 'ERROR' ]
	data: {
		userID: string,
		avatar: string,
		nick: string,
	}
}
```

Поддержка клиентом | Поддержка сервером
--- | ---
:no_entry_sign: | :no_entry_sign:  
