## Функция request на стороне Raspberry
### clapi.device.request(CODE:int[, ARG1:float, ARG2:float, ...])

Функция request отправляет на устройство команду и дожидается ответа. Возвращает JSON, который устройство пришлет в ответ на команду.

Пусть устройство и именем "device" следит за состоянием кнопки (нажата либо отпущена). Тогда мы можем дождаться отпускания кнопки, периодически спрашивая устройство. На команду 4 устройство должно прислать JSON `{"is_pressed":true}` если кнопка нажата, и `{"is_pressed":false}` если отпущена.

```
import time
import clapi as api
api.start() # подключаемся ко всем устройствам

# дожидаемся пока кнопку отпустят
while api.device.request(4).get("is_pressed", False):
    print("Waiting...")

# делаем дела...
```

## Асинхронная функция request на стороне Raspberry
### clapi.device.request_async(CODE:int[, ARG1:float, ARG2:float, ...])