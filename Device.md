Девайс  - программная абстракция некоторого реального устройства, которая содержит все необходимое для работы с ним. Зачастую при создании ноды, управляющей несколькими приборами удобнее вынести все методы и параметры, относящиеся к конкректному прибору, в отдельный класс. В библиотеке plexus родительским классом всех таких объектов является BaseDevice.  

Для примера создадим максимально бесполезный девайс, который может ответить на команду пользователя, и выдать текущее время или дату.  

```
import time
from pprint import pprint
from datetime import datetime
from plexus.nodes.node import Command
from plexus.devices.base_device import BaseDevice


class DatetimeDevice(BaseDevice):
    """
    this device can send you current date or time
    very useful, isn`t it?
    """

    def time_command(self, param: str):
        if param == "date":
            date = datetime.now().strftime("%Y:%m:%d")
            return date
        elif param == "time":
            timee = datetime.now().strftime("%H:%M:%S")
            return timee
        else:
            return "very big error"

    def __init__(self, name: str):
        super().__init__(name)
        self._annotation = "this device can send you current date or time,  very useful, isn`t it?"
        self._status = "started"

        time_command = Command(
            name="datetime",
            annotation="returns date or time",
            output_kwargs={"answer": "str"},
            input_kwargs={"param": "str"},
            action=self.time_command
        )
        self.add_command(time_command)

        pprint("available commands for me {}".format(self._available_commands))




if __name__ == "__main__":
    d = DatetimeDevice(
        name="fuu"
    )
    d("datetime", **{"param": "date"})
    time.sleep(2)
    d("datetime", **{"param": "time"})
    time.sleep(2)

```

Разберем код по частям:   
Каждый девайся пользователя должен быть создан как наследник класса `BaseDevice`:   
```
class DatetimeDevice(BaseDevice):
```


```
    def __init__(self, name: str):
        super().__init__(name)
```

При создании девайса необходимым аргументом является его имя. Если у ноды несколько девайсов, имена у  них должны быть разными.
Имя также нужно передать в инит родительского класса с помощью `super()`.
```
    self._annotation = "this device can send you current date or time,  very useful, isn`t it?"
    self._status = "started"
```
`self._annotation` - описание девайса, лучше сделать адекватным, потому что именно оно выдается пользователю при отправке команды `info`  
```
        time_command = Command(
            name="datetime",
            annotation="returns date or time",
            output_kwargs={"answer": "str"},
            input_kwargs={"param": "str"},
            action=self.time_command
        )
        self.add_command(time_command)
```
Далее в ините необходимо создать все команды - объекты класса `Command`,  в которые надо передать имя, описание, выходные и входные аргументы, а также ссылку на функцию, которая должна выполняться устройством при вызове это команды пользователем. Следует уточнить что `input_kwargs` и реальные входные параметры функции, на которую мы даем ссылку должны совпадать.   
Чтобы наше виртуальное устройство приняло новую команду и стало с ней работать нужно добавить `self.add_command(time_command)`  

Чтобы затем вызвать где-нибудь метод нашего виртуального устройства достаточно вызвать его как функцию:   
```
d("datetime", **{"param": "date"})
``` 
и передать в параметрах имя функции и ее аргументы в виде `**{"param": value}`  

