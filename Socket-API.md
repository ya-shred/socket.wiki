# Общий алгоритм работы
1. При подключении пользователь должен отправить сообщение Authenticate.authenticate
2. После успешной проверки сервером, сервер отвечает сообщением Authenticate.authenticated и отправляет Message.users, Message.channels, если ошибка авторизации, то сообщение Status. Всем остальным отправляет Message.user_connected сообщая, что пользователь подключился.
3. Далее пользователь может отправлять любое сообщение Command
4. Сервер обрабатывает сообщение, возвращает пользователю сообщение Status и отправляет, в случае необходимости, другим пользователям сообщения Message
5. В случае отключения пользователя всем остальным отправляется сообщение Message.user_disconnected

# Типы сообщений

## Общая структура

```JS
{
 // Тип сообщения
 type: {String},
 // Тело сообщения
 data: {Object}
}
```

## Authenticate
### Authenticate.authenticate
```JS
{
  type: 'authenticate',
  data: {
    // ИД пользователя
    userId: {String}
  }
}
```

### Authenticate.authenticated
```JS
{
  type: 'authenticated',
  data: {
    // информация о текущем пользователе
    user: {User}
  }
}
```
## Command
Данные сообщения приходят только от пользователя на сервер.
### Command.send_message
```JS
{
  type: 'send_message',
  data: {
    // Канал, в который отправляется сообщение
    channel: {String},
    // Отправляемое сообщение
    message: {String}
  }
}
```

### Command.history
```JS
{
  type: 'history_request'
}
```

## Message
Данные сообщения приходят только от сервера клиенту.

### Message.users
Информация о пользователях
```JS
{
  type: 'users_info',
  data: {
    users: [ {User} ]
  }
}
```

### Message.channels
Информация о каналах
```JS
{
  type: 'channels_info',
  data: {
    channels: [ {Channel} ]
  }
}
```

### Message.history
```JS
{
  type: 'history_response',
  data: {
    // История сообщений
    history: Message.new_message[]
  }
}
```

### Message.new_message
Отправить всем новое сообщение
```JS
{
  type: 'new_message',
  data: {
    // Timestamp сообщения
    datetime: {Number},
    // ИД пользователя, отправившего сообщение
    userId: {String}
    // Текст сообщения
    message: {String},
    // Канал сообщения
    channel: {String}
  }
}
```

### Message.user_connected
```JS
{
  type: 'user_connected',
  data: {
    // ИД подключившегося пользователя
    userId: {Number}
  }
}
```

### Message.user_disconnected
```JS
{
  type: 'user_disconnected',
  data: {
    // ИД отключившегося пользователя
    userId: {Number}
  }
}
```

## Status
В ответ на любой запрос пользователя сервер отвечает данным типом сообщения, подтверждая полученный запрос, либо возвращает ошибку
```JS
{
  type: 'status',
  data: {
    // error - в случае ошибки, ok - в случае успеха
    status: {String},
    // Сообщение об ошибки, либо дополнительная информация
    message: {String}
  }
}
```