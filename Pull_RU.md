## Функция pull на стороне Raspberry
### clapi.device.pull()

Функция `pull` возвращает JSON, присланный устройством. Функция блокирует выполнение программы до тех пор пока от устройства не придет сообщение.

Пусть наше устройство присылает нам раз в секунду информацию о том, нажата кнопка или нет. Если кнопка нажата, то приходит JSON `{"is_pressed":true}`, если отпущена, то `{"is_pressed":false}`.

Тогда если мы хотим дождаться, когда кнопку отпустят, мы можем написать следующий код:

```
import clapi as api
api.start() # подключаемся к устройствам

is_pressed = True
while is_pressed: # дожидаемся пока кнопку не отпустят
    is_pressed = api.device.pull()\ # в ответ нам придет JSON, поетому можем вызвать get
                           .get("is_pressed", False)
```

## Отправляем простое сообщение с Arduino

Ардуние нет разницы, каким образом ожидают от нее сообщения, поэтому в любом случае для отправки используются функции query() и send().

```
#include <Clapi.h>
Clapi *api = new Clapi();

// это тот самый listener
void listener(int code, int argsCount, float args[]) {
    // пусто :(
}

void setup() {
    api->init();
    api->setMessageListener(listener); // укажем listener для обработки входящих команд
    api->query("device_id", "device")->send(); // имя этого устройства - "device"
    pinMode(10, INPUT);
}

void loop() {
    api->processInput(); // вызываем как можно чаще, чтоб вовремя реагировать на команды
    delay(1000); // раз в секунду
    api ->query("is_pressed", (digitalRead(10) == 1))
        ->send(); // отправляем состояние кнопки
}
```


Если мы отвечаем на request, request_async, или long_poll_async, то должны использовать вместо `send()` метод `send(CODE)`, где CODE - номер команды на которую мы отправляем ответ. Подробнее на страничке [request](https://github.com/tonykolomeytsev/kekmech-clapi-raspberry/wiki/Request_RU) и [long-poll](https://github.com/tonykolomeytsev/kekmech-clapi-raspberry/wiki/LongPoll_RU).
