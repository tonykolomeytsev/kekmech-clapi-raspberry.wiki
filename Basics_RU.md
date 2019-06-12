## Идеология

Clapi - библиотека написанная для трёх платформ, упрощающая наладку управления Arduino и STM32 Nucleo с помощью Raspberry Pi. Основная идеология состоит в том, что одноплатник может отправлять на МК простые команды, состоящие из целочисленного номера и вещественных аргументов. Обратная связь от МК реализована в формате [JSON](https://www.json.org/json-ru.html).

**Почему сделано именно так?**

1. Массив байт МК может парсить очень быстро. Поэтому задержка между отправкой команды и её исполнением для человека не заметна.
2. Вы не сможете перенести высокоуровневый функционал на МК, потому что полноценное сообщение можно передать в виде JSON только в одну сторону))) Это хорошо что не сможете. 
3. Разработка с бОльшим шансом будет укладываться в основы теории автоматического управления при таком формате общения между устройствами.

## Установка соединения

После вызова `clapi.start()` Raspberry автоматически найдет все устройства, подключенные к ней по USB и попробует с ними связаться. Этот процесс называется [handshake](https://github.com/tonykolomeytsev/kekmech-clapi-raspberry/wiki/Handshake_RU). Во время него устройства должны сами прислать JSON вида `{"device_id":<какой-нибудь id>}`. После этого к каждому устройству, подключенному в библиотеке, можно будет обращаться по имени, которое он прислал в поле device_id.
Например, пусть во время [handshake](https://github.com/tonykolomeytsev/kekmech-clapi-raspberry/wiki/Handshake_RU) подключенная ардуника прислала JSON `{"device_id","kek"}`. Тогда чтобы отправить ей команду, достаточно будет обратиться к ней по имени в коде:

```
clapi.kek.push(SOME_CMD, *SOME_ARGS)
```

## Основные функции на стороне Raspberry

Библиотеки под МК достаточно просты, самые большие абстракции выстроены в библиотеке для Raspberry. Кроме стандартных, блокирующих команд для отправки команд (лол), там появились асинхронные, выполняющиеся в отдельном потоке.

Если вы пишете код на стороне Raspberry, то для вас существует всего три простых функции, и три асинхронных.
**Простые функции:**
1. Функция [push](https://github.com/tonykolomeytsev/kekmech-clapi-raspberry/wiki/Push_RU): `clapi.device.push(CODE[, ARG1, ARG2, ..., ARGN])` - функция, отправляющая команду под номером CODE с аргументами ARG#
2. Функция [pull](https://github.com/tonykolomeytsev/kekmech-clapi-raspberry/wiki/Pull_RU): `clapi.device.pull()` - функция, блокирующая основной поток, дожидается входящего сообщения от устройства. Возвращает JSON, который нам прислало устройство.
3. Функция [request](https://github.com/tonykolomeytsev/kekmech-clapi-raspberry/wiki/Request_RU): `clapi.device.request(CODE[, ARG1, ARG2, ..., ARGN])` - функция отправляет команду как push, после чего дожидается ответа как pull. По сути это просто сокращение последовательного вызова push и pull.

Асинхронные функции сами по себе не отправляют на устройства никаких команд, они генерируют объекты типа `Task`, у которых можно вызвать метод `execute()`, который уже в отдельном потоке отправит на своё устройство команду:
1. Асинхронная функция [push](https://github.com/tonykolomeytsev/kekmech-clapi-raspberry/wiki/Push_RU): `clapi.device.push_async(CODE[, ARG1, ARG2, ..., ARGN])` - вернет экземпляр класса Push (наследник Task).
2. Асинхронная функция [request](https://github.com/tonykolomeytsev/kekmech-clapi-raspberry/wiki/Request_RU): `clapi.device.request_async()` - вернет экземпляр класса Request (наследник Task).
3. Асинхронная функция [long-poll](https://github.com/tonykolomeytsev/kekmech-clapi-raspberry/wiki/LongPoll_RU): `clapi.device.long_poll_async(CODE[, ARG1, ARG2, ..., ARGN])` - вернет экземпляр класса LongPoll (наследник Task).

Если вы используете асинхронные методы, то пожалуйста, не используйте обычные, иначе вы нарушите потокобезопасность кода. 

Подробнее про каждую функцию и про то, как её использовать, читайте по ссылкам в названиях функций.

## Основные функции на стороне Arduino

1. Ардуинка дожидается входящих команд путем постоянного вызова функции `Clapi::processInput()`. Автоматически парсит присланную команду (вытаскивает из массива байт целочисленный номер и вещественные аргументы) и передаёт управление функции, которыа называется `listener`. [Подробнее о функции](https://github.com/tonykolomeytsev/kekmech-clapi-raspberry/wiki/ProcessInput_RU).

2. Функция query: `Clapi::query(key, value)` - добавляет к JSON ответу строку вида ` key: value, `. [Подробнее про query](https://github.com/tonykolomeytsev/kekmech-clapi-raspberry/wiki/Query_RU).

3. Для того чтобы сообщение было отправлено, надо вызвать функцию send: `Clapi::send()`. [Подробнее про send](https://github.com/tonykolomeytsev/kekmech-clapi-raspberry/wiki/Send_RU).

Поддерживается method-chaining. Пример отправки сообщения:

```
api ->query("sensor1", s1)
    ->query("sensor2", s2)
    ->query("status", "ok")
    ->send()
```

**ВАЖНО**: если вы используете асинхронные функции на стороне Raspberry, то вместо `send()` надо использовать `send(CODE)`, где CODE - номер команды, на которую вы отвечаете, отправляя сообщение. Подробнее (и понятнее) на страничке, посвященной [request_async](https://github.com/tonykolomeytsev/kekmech-clapi-raspberry/wiki/Request_RU).

## Основные функции на стороне Nucleo

> Этот раздел будет дописан когда прокрастинация отпустит меня.
