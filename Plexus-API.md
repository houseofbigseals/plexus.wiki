Ноды могут общаться друг с другом и с пользователем используя объекты класса `Message`
Он создан исключительно для удобства хранения всех данных, связанных с сообщением внутри сети plexus, и представляет собой по сути [словарь](https://github.com/houseofbigseals/plexus/blob/dev/src/plexus/nodes/message.py) с несколькими методами для более красивого отображения содержимого сообщения.  

Пользователь может самостоятельно создавать такие объекты-сообщения:  
```
from plexus.nodes.message import Message

relay_msg = Message(
    addr="tcp://10.9.0.24:5569",
    device="avr_relay",
    command="off",
    data={"channel": 1}
    )
```

`addr` - адрес ноды-адресата в формате "tcp://хост:порт"  
`device` - имя девайса этой ноды, к которому мы хотим сделать запрос  
`command` - название команды, которую должен выполнить выбранный девайс  
`data` - входные аргументы для выбранной команды в формате словаря {"param1": 1, "param2": 123}  

Следует уточнить что иногда у ноды есть команды, не привязанные ни к каким девайсам, в терминологии  сети plexus это так называемые __системные сообщения__. Они созданы для того, чтобы реализовывать сугубо системные задачи ноды, например команды `info` или `kill`. Системная команда ноды может также быть определена пользователем при создании ноды, например чтобы проделать какую-то сложную последовательность команд ведомых устройств.   
Чтобы сделать запрос к системной команды нужно вместо имени девайса в поле `device` сообщения вписать снова адрес ноды.  Вот пример:  

```
hello_msg = Message(
    addr="tcp://10.9.0.24:5569",
    device="tcp://10.9.0.24:5569",
    command="info"
)
```

Вообще пользоваться командой "info" удобно - она выдает в виде огромного дерева всю структуру ноды : ее описание, системные команды, девайсы, а затем рекурсивно все команды всех девайсов и их команды и тд.   

Чтобы отправить сообщение ноде, не создавая новую ноду, можно применить объект АПИ `PlexusUserApi`   
```
import plexus.utils.console_client_api as ccapi

network = [
        {"address": "tcp://10.9.0.24:5569"}
]


user_api = ccapi.PlexusUserApi(
     endpoint="tcp://10.9.0.24:5151",
     list_of_nodes=network
)
```
Для этого достаточно дать объекту апи никем не занятый адрес и текущую конфигурацию сети. Чтобы отправить сообщение какой-то ноде нужно вызвать метод `send_msg`. Например так:  
```
ans = user_api.send_msg(hello_msg)
parsed_ans = Message.print_zmq_msg(ans)
print(parsed_ans)
```
Для того, чтобы красиво вывести сообщение, удобно ответ на него распарсить методом `Message.print_zmq_msg(ans)`


Соберем все вместе:  

```
import plexus.utils.console_client_api as ccapi
from plexus.nodes.message import Message


if __name__ == "__main__":
    network = [
        {"address": "tcp://10.9.0.24:5569"}
    ]

    relay_msg = Message(
    addr="tcp://10.9.0.24:5569",
    device="avr_relay",
    command="off",
    data={"channel": 1}
    )

    hello_msg = Message(
    addr="tcp://10.9.0.24:5569",
    device="tcp://10.9.0.24:5569",
    command="info"
    )

    user_api = ccapi.PlexusUserApi(
        endpoint="tcp://10.9.0.24:5121",
        list_of_nodes=network
    )

    ans = user_api.send_msg(hello_msg)
    print("ans is: {}".format(ans))
    parsed_ans = Message.print_zmq_msg(ans)
    print(parsed_ans)

    ans = user_api.send_msg(relay_msg)
    print(ans)
    parsed_ans = Message.print_zmq_msg(ans)
    print(parsed_ans)

```

Следует сделать отступление о том, что ZMQ использует совершенно [другой](https://zeromq.org/messages/) формат сообщений, никак не связанный с классом `Message`.  