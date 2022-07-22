### Как работают ноды.

Начнем с создания тестовой сети из одной ноды, которая будет периодически выводить в stdout сообщение "Hello world!"  

Вот ее полный код:  
```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

from plexus.nodes.node import BaseNode, PeriodicCallback



class HelloWorldNode(BaseNode):
    """

    """
    def __init__(self, endpoint: str, list_of_nodes: list, is_daemon: bool = True):
        super().__init__(endpoint, list_of_nodes, is_daemon)
        self._annotation = "node for system tests"
        # self._devices.extend([])
        self.sleep_timer_delay = 0  # global sleep interval can be modified inside system_timer in ms
        self.time_quant = 10  # ms

    def custom_preparation(self):
        self.logger("custom init")
        self.system_stage_flag = "started"
        self.system_timer = PeriodicCallback(self.on_system_timer, self.time_quant)  # ms
        self.system_timer.start()


    def on_system_timer(self):
        if self.sleep_timer_delay > 0:
            # it means that we have to wait some more time
            # lets decrease global delay timer
            self.sleep_timer_delay = self.sleep_timer_delay - self.time_quant

        else:
            self.logger("test periodic callback is alive!")
            self.sleep_timer_delay = 2000  #ms


if __name__ == "__main__":
    list_of_nodes1 = [
        {"address": "tcp://127.0.0.1:5678"}
    ]
    n1 = HelloWorldNode(endpoint=list_of_nodes1[0]['address'], list_of_nodes=list_of_nodes1)
    n1.start()
    n1.join()
```

Разберем его по порядку: 

Сначала мы должны создать объект-наследник класса BaseNode. Это основной способ создания пользовательских нод. В `__init__` этого объекта нужно вызвать `super().__init__(endpoint, list_of_nodes, is_daemon)`. Класс BaseNode - это виртуальный класс, наследник класса Process из библиотеки [multiprocessing](https://docs.python.org/3/library/multiprocessing.html). Поэтому в наборе его стартовых параметров есть параметр is_daemon - это значит что процесс нашей ноды будет работать в фоновом режиме. [Подробнее тут](https://superfastpython.com/daemon-process-in-python/)   В `__init__` ноды пользователь обычно создает переменные - атрибуты класса.
```
class HelloWorldNode(BaseNode):
    """

    """
    def __init__(self, endpoint: str, list_of_nodes: list, is_daemon: bool = True):
        super().__init__(endpoint, list_of_nodes, is_daemon)
        self._annotation = "node for system tests"
        # self._devices.extend([])
        self.sleep_timer_delay = 0  # global sleep interval can be modified inside system_timer in ms
        self.time_quant = 10  # ms
```
 
У абстрактного класса BaseNode есть один чисто виртуальный метод, который должен переопределить любой класс-наследник: `custom_preparation(self)`. В нем пользователь создает новые объекты типа `PeriodicCallback` и запускает их. `PeriodicCallback` это абстракция из фреймворка tornado, (ZMQ использует его для реализации цикла обработки событий) она позволяет периодически запускать функцию пользователя через заданные промежутки времени. Подробнее можно посмотреть тут: [Tornado ioloop and all](https://www.tornadoweb.org/en/stable/ioloop.html)


```
    def custom_preparation(self):
        self.logger("custom init")
        self.system_stage_flag = "started"
        self.system_timer = PeriodicCallback(self.on_system_timer, self.time_quant)  # ms
        self.system_timer.start()
```

Последнее что необходимо сделать - написать ту функцию, которая будет периодически вызываться с помощью созданного ранее объекта  `PeriodicCallback` . 

```
    def on_system_timer(self):
        if self.sleep_timer_delay > 0:
            # it means that we have to wait some more time
            # lets decrease global delay timer
            self.sleep_timer_delay = self.sleep_timer_delay - self.time_quant

        else:
            self.logger("test periodic callback is alive!")
            self.sleep_timer_delay = 2000  #ms
```

Вообще-то это может быть просто функция вида:  

```
def on_system_timer(self):
    print("test periodic callback is alive!")
```

Использовать таймеры в ноде не обязательно, но в таком случае это будет пассивная нода - она просто будет отвечать на запросы, но сама ничего не будет делать. Таким образом для создания ноды достаточно пронаследоваться от `BaseNode` и переопределить в нем метод `custom_preparation`. 

Как теперь ее запустить?
В main нужно создать сеть - список адресов нод, которые в ней будут находиться. На данный момент ноды не умеют искать друг друга в сети, поэтому пользователь явно задает список нод с их адресами, и потом передает его каждой создаваемой ноде. В качестве адреса нужно задать строку вида "tcp://127.0.0.1:5678", где вместо 127.0.0.1 - ip-адрес компьютера, на котором запущена нода, а 5678 - порт.  

```
if __name__ == "__main__":
    list_of_nodes1 = [
        {"address": "tcp://127.0.0.1:5678"}
    ]
    n1 = HelloWorldNode(endpoint=list_of_nodes1[0]['address'], list_of_nodes=list_of_nodes1)
    n1.start()
    n1.join()
```

После создания объекта n1 класса `HelloWorldNode` нужно его запустить , для этого нужно применить метод `start()`. При этом выполнится функция 
`custom_preparation`, запустятся таймеры и нода перейдет в основной цикл работы.  
Так как нода - наследник класса Process, можно перейти основным потоком в ожидание завершения ее работы, для этого нужен метод `join()`. При этом основной процесс заснет, и проснется только тогда, когда завершится процесс нашей ноды. 

Чтобы создать две или больше нод, нужно добавить их адреса в список нод сети, а потом  обе запустить методом `start()`

```
if __name__ == "__main__":
    list_of_nodes1 = [
        {"address": "tcp://127.0.0.1:5678"},
        {"address": "tcp://127.0.0.1:5679"}
    ]
    n1 = HelloWorldNode(endpoint=list_of_nodes1[0]['address'], list_of_nodes=list_of_nodes1)
    n2 = HelloWorldNode(endpoint=list_of_nodes1[1]['address'], list_of_nodes=list_of_nodes1)
    n1.start()
    n2.start()
    n1.join()
```
В stdout можно будет увидеть как они общаются, отправляя друг другу команду `ping`. Если же создать две разные сети, то ноды не смогут друг друга найти.  