# Содержание
1. [Мини-глоссарий](#title1)
2. [Назначение](#title2)
3. [Аналоги и аналогии](#title3)
4. [Диаграмма взаимодействий](#title4)
5. [Views (CLI) и Contoller](#title5)
6. [Controller и Daemon](#title6)

# <a id="title1">Мини-глоссарий</a>
* View - внешние интерфейсы доступа к утилите. Как пример: web, SDK, CLI.
* CLI - интерфейс коммандной строки, один из view.
* Daemon (далее Демон) - программа-сервис, обеспечивающая непосредственный контроль над контейнерами.
# <a id="title2">Назначение</a>
Controller (далее Контроллер) обеспечивает уницифированный программный интерфейс (API) для различных view для взаимодействия с утилитой и, в частности, с Демоном.
# <a id="title3">Аналоги и аналогии</a>
> Контроллер это как контроллер из MVC, только у нас есть только view (например CLI) и controller.
>
> --<cite>Игорь</cite>
## Docker API
Docker API - RESTful API со стороны сервера (Docker Demon'а), принимающая HTTP запросы в качестве команд и отвечающая JSON'ами.

# <a id="title4">Диаграмма взаимодействий</a>
```mermaid
flowchart TB;

title: CLI и Controller {
  near: bottom-center
  shape: text
  style: {
    font-size: 32
  }
}

direction: right

App: {
  CLI -> Controller: execute()
  Controller -> CLI: read()
}

App.Controller -> Daemon.Imp: JSON request {
  style: {
    stroke-dash: 3
  }
}
Daemon.Imp -> App.Controller: JSON answer {
  style: {
    stroke-dash: 3
  }
```
* CLI и Контроллер - это один процесс. Демон - другой.
* Коммуникация между CLI и Контроллером происходит в коде - CLI напрямую вызывает методы Контроллера с необходимыми аргументами для общения с Демоном, получает от Контроллера ответы на запросы.
* Коммуникация между Контроллером и Демоном происходит через механизм сокетов. И запросы со стороны Контроллера, и ответы со стороны Демона представяют из себя JSON, которые и используются для общения.

# <a id="title5">Views (CLI) и Controller</a>
JTBD

# <a id="title6">Controller и Daemon</a>
JTBD


