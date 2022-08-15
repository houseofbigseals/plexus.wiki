### Как в целом это устроено  

Проект представляет собой группу подмодулей, содержащих функционально сгруппированные скрипты для создания нод  

Все модули хранятся в папке plexus. В ней есть:  
```
plexus/
├── LICENSE
├── dist
├── pyproject.toml
├── README.md
├── requirements.txt
├── setup.cfg
├── src/
│   └──plexus
│		├── __init__.py
│   	└── nodes_package/
│       	├── __init__.py
│       	└── example.py
│   	└── smth_package/
│       	├── __init__.py
│       	└── example.py
│   	└── .../
│       	├── __init__.py
│       	└── ...
└── tests/
```  
Каждая папка в src/plexus/ хранит подмодуль нашей либы, который умеет делать что-то свое. Иногда они могут ссылаться друг на друга таким образом:  
```
from plexus.nodes_package.example import somefunc  
```  
Вроде бы это нормально  

https://packaging.python.org/en/latest/tutorials/packaging-projects/  

#### Как установить простым способом

- Скачать wheel-файл из папки dist репозитория:  

- Сделать новый venv и  
```
python3 -m venv new_env  

```  
- активировать его
```
source new_env/bin/activate  
```
- войти в папку, где лежит скачанный wheel-файл, и    

- установить wheel-файл:  
```
python3 -m pip install super_package_hahah-0.0.1-py3-none-any.whl --upgrade  
```
- теперь, активируя этот venv, вы можете работать с собранным проектом, не боясь загадить всяким мусором свой основной питон и его dist-packages. Чтобы выйти из venv нужно ввести   
```
deactivate
```  
- важное примечание: ваши файлы не должны находиться внутри папки venv. То есть вы этот venv активируете, а затем идете в другую папку и там пишете код и запускаете его. Питон будет настроен на это виртуальное окружение где бы ни был ваш проект, пока вы не деактивируете venv. Также важно настроить .gitignore так, чтобы папка venv в него не попадала.

- можно настроить ваш Pycharm для работы с вашим кастомным виртуальным окружением.   
https://www.jetbrains.com/help/pycharm/creating-virtual-environment.html#existing-environment  

### Как сбилдить новый wheel-файл после внесения изменений в код

1. Собрать wheel-файл:  

- Перейти в основную папку проекта, где лежит .toml-файл и   
- собрать новый wheel-файл, используя build:  
```
python3 -m build
```
- он появится в подпапке dist  

2. Установить этот новый wheel-файл чтобы потестить:  

- активировать венв если вы почему-то этого не сделали
```
source new_env/bin/activate  
```   

- установить wheel-файл:  
```
python3 -m pip install super_package_hahah-0.0.1-py3-none-any.whl --upgrade  
```
теперь можно локально потестить улучшения  


#### Как писать .cfg-файл  и pyproject.toml  

Чтобы билдить код в установочные wheel-файлы нужно добавить в проект два конфига:  
- setup.cfg  
- pyproject.toml
более подробно о них можно прочесть  [здесь](https://setuptools.pypa.io/en/latest/userguide/quickstart.html)  

пример для pyproject.toml:  
```
[build-system]
requires = [
    "setuptools>=42",
    "wheel"
]
build-backend = "setuptools.build_meta"
```

несколько файлов для примера .cfg-файла :

- зависимости пишем после после  
`install_requires =  `  
- модули, которые надо включать, надо писать после  
```
[options.packages.find]
where = src
```

вот пример  

```
[metadata]
name = example-package-BIG-BROWN-MONKEY
version = 0.0.1
author = Example Author
author_email = author@example.com
description = A small example package
long_description = file: README.md
long_description_content_type = text/markdown
url = https://github.com/pypa/sampleproject
project_urls =
    Bug Tracker = https://github.com/pypa/sampleproject/issues
classifiers =
    Programming Language :: Python :: 3
    License :: OSI Approved :: MIT License
    Operating System :: OS Independent

[options]
package_dir =
    = src
packages = find:
install_requires = 
	requests
	peppercorn
	pytest
python_requires = >=3.6

[options.packages.find]
where = src
include=example_package, example_package_2
```

