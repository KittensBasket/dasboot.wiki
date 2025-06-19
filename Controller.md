# Содержание
1. [Назначение](#title1)
2. [Диаграмма взаимодействий](#title2)
3. [CLI и Contoller](#title3)
4. [Controller и Daemon](#title4)

# <a id="title1">Назначение</a>
Controller (далее Контроллер) обеспечивает уницифированный программный интерфейс (API) для различных view для взаимодействия с утилитой и, в частности, с Демоном.

# <a id="title2">Диаграмма взаимодействий</a>
# Схема

```mermaid
flowchart

subgraph FrontEnd ["Front-end"]
    UI
    CLI
    SDK
end

User
Controller

style UI stroke-dasharray: 5 5
style SDK stroke-dasharray: 5 5

User -..-> UI
User -..-> SDK
User ---> CLI

SDK -..-> Controller
CLI ---> Controller
UI -..-> Controller

subgraph Core ["Core"]
    Coordinator
    Daemon
    Container_1
    Container_2
end

Controller <---> |"Linux-sockets"| Daemon

Daemon <---> Coordinator
Coordinator <---> |"Linux-sockets"| Container_1
Coordinator <---> |"Lunux-sockets"| Container_2
```

* Коммуникация между CLI и Контроллером происходит в коде - CLI напрямую вызывает методы Контроллера с необходимыми аргументами для общения с Демоном.
* Коммуникация между Контроллером и Демоном происходит через механизм сокетов.
* Коммуникация между Контроллером и SDK/UI будет происходить через механизм сетевых протоколов. (**_В планах на будущее_**)

# <a id="title3">CLI и Controller</a>
Пользователь вводит команду в терминале, и CLI парсит её, сохраняя параметры в соответствующую структуру. Затем структура преобразуется в protobuf-сообщение и передаётся в нужный метод контроллера.

# <a id="title4">Controller и Daemon</a>
Контроллер и Демон обмениваются данными через Unix-сокет, обеспечивая быструю и безопасную передачу. Контроллер сериализует полученное от CLI protobuf-сообщение, отправляет его Демону и ждёт ответа. Демон выполняет операцию и возвращает результат, после чего соединение закрывается.