# Содержание
[Системные команды](#title1)
* [Версия Dasboot](#title11)
* [Информация о Dasboot](#title12)
* [Help по Dasboot](#title13)
* [Help по команде](#title14)

[Работа с контейнером](#title2)
* [Создать и запустить контейнер](#title21)
* [Создать контейнер по DasbootFile](#title22)
* [Запустить контейнер](#title23)
* [Остановить работу контейнера](#title24)
* [Показать список контейнеров](#title25)
* [Удалить контейнер](#title26)
* [Выполнение команды в запущенном контейнере](#title27)
* [Подключение терминала к работающему контейнеру](#title28)

***

<br><br><br>


# <a id="title1">Системные команды</a>


## <a id="title11">Версия Dasboot</a>
``` bash
 dasboot --version 
```
### Описание
> Вывод версии программы
<details>
  <summary>Примеры команды в Docker и Podman</summary>

Docker:
```bash
 docker --version 
```

Podman:
```bash
 podman --version 
```

</details>
<br>

## <a id="title12">Информация о Dasboot</a>
(**_Пока не реализовано_**)
```bash
dasboot info
```
### Описание
> Отображает информацию о текущей конфигурации Dasboot клиента и демона, установленного на машине.

<details>
  <summary>Примеры команды в Docker и Podman</summary>

Docker:
``` bash
  docker info [OPTIONS]
```

Podman:
``` bash
  podman info [OPTIONS]
```

</details>

<br>

## <a id="title13">Help по Dasboot</a>
``` bash
 dasboot --help
```
### Описание
> Вывод списка доступных команд
<details>
  <summary>Примеры команды в Docker и Podman</summary>

Docker:
``` bash
 docker --help 
```

Podman:
``` bash
 podman --help
```
</details>

<br>

## <a id="title14">Help по команде</a>
``` bash
dasboot <command> --help
```
### Описание
> Вывод документации по заданной команде
<details>
  <summary>Примеры команды в Docker и Podman</summary>

Docker:
``` bash
 docker <command> --help
```

Podman:
``` bash
 podman <command> --help
```

</details>


***


<br><br><br>




# <a id="title2">Работа с контейнером</a>
## <a id="title21">Создать и запустить контейнер</a>
(**_Пока не реализовано_**)
```bash
dasboot run [OPTIONS]
```
### Описание
> Создаёт и запускает контейнер из стандартного образа.
### OPTIONS
> -n, --name=
>
> Флаг для указания имени контейнера
<details>
  <summary>Примеры команды в Docker и Podman</summary>

Docker:
``` bash
 docker run [OPTIONS] <image-name>
```

Podman:
``` bash
 podman run [OPTIONS] <image_name>
```

</details>

<br>

## <a id="title22">Создать контейнер по DasbootFile</a>
```bash
dasboot build [OPTIONS]
```
### Описание
> Создаёт контейнер из DasbootFile.
>
> DasbootFile - это файл с описанием параметров контейнера
>
### OPTIONS
> -n , --name=
>
> Флаг для указания имени контейнера
>
> -f, --file=
>
> Флаг для указания пути до контейнера
<details>
  <summary>Примеры команды в Docker и Podman</summary>

Docker:
``` bash
 docker build <path-to-Dockerfile>
```
``` bash
 docker build -t <image-name>:<tag> <path-to-Dockerfile>
```

Podman:
``` bash
 podman build <path-to-Dockerfile>
```

</details>

<br>

## <a id="title23">Запустить контейнер</a>
```bash
dasboot start [OPTIONS]
```
### Описание
> Запускает контейнер по имени или по id в зависимости от указанных options.
### OPTIONS (Флаги)
> -n , --name=
> 
> Флаг для указания имени/имён
>
> -i , --id=
>
> Флаг для указания id контейнера/контейнеров

<details>
  <summary>Примеры команды в Docker и Podman</summary>

Docker:
``` bash
  docker start [OPTIONS] CONTAINER [CONTAINER...]
```

Podman:
``` bash
  podman start [OPTIONS] CONTAINER
```

</details>

<br>

## <a id="title24">Остановить работу контейнера</a>
```bash
dasboot stop [OPTIONS]
```
### Описание
> Останавливает работу контейнера. Можно указать как имя контейнера, так и его id (см. options).
### OPTIONS (Флаги)
> -n , --name=
> 
> Флаг для указания имени/имён
>
> -i , --id=
>
> Флаг для указания id контейнера/контейнеров

<details>
  <summary>Примеры команды в Docker и Podman</summary>

Docker:
``` bash
  docker stop [OPTIONS] CONTAINER
```

Podman:
``` bash
  podman stop [OPTIONS] CONTAINER
```

</details>

<br>

## <a id="title25">Показать список контейнеров</a>
```bash
dasboot ps [OPTIONS]
```
### Описание
> Выводит список контейнеров.
### OPTIONS (Флаги)
> -a, --all=
>
> Вывод списка всех контейнеров, включая остановленные.
<details>
  <summary>Примеры команды в Docker и Podman</summary>

Docker:
``` bash
  docker ps [OPTIONS]
```

Podman:
``` bash
  podman ps [OPTIONS]
```

</details>

<br>

## <a id="title26">Удалить контейнер</a>
```bash
dasboot rm [OPTIONS]
```
### Описание
> Удаляет контейнер по имени или его id, в зависимости от указанных options.
### OPTIONS (Флаги)
> -n , --name=
> 
> Флаг для указания имени/имён
>
> -i , --id=
>
> Флаг для указания id контейнера/контейнеров

<details>
  <summary>Примеры команды в Docker и Podman</summary>

Docker:
``` bash
  docker rm [OPTIONS] CONTAINER
```

Podman:
``` bash
  podman rm [OPTIONS] CONTAINER
```

</details>

<br>

## <a id="title27">Выполнение команды в запущенном контейнере</a>
```bash
dasboot exec [OPTIONS]
```
### Описание
> Выполнить команду или несколько команд в уже запущенном контейнере.
### OPTIONS (Флаги)
> -n , --name=
> 
> Флаг для указания имени/имён
>
> -i , --id=
>
> Флаг для указания id контейнера/контейнеров
>
> -d , --detach=
> 
> Запуск команды в фоновом режиме
<details>
  <summary>Примеры команды в Docker и Podman</summary>

Docker:
``` bash
  docker exec [OPTIONS] CONTAINER COMMAND [ARG...]
```

Podman:
``` bash
  podman exec [OPTIONS] CONTAINER [COMMAND [ARG...]]
```

</details>

<br>

## <a id="title28">Подключение терминала к работающему контейнеру</a>
(**_Пока не реализовано_**)
```bash
dasboot attach [OPTIONS]
```
### Описание
> Подключить терминал к работающему контейнеру по его ID или имени для интерактивного управления и просмотра его вывода.
### OPTIONS (Флаги)
> -n , --name=
> 
> Флаг для указания имени/имён
>
> -i , --id=
>
> Флаг для указания id контейнера/контейнеров
>
> --no-stdin=
> 
> Не подключать стандартный ввод
<details>
  <summary>Примеры команды в Docker и Podman</summary>

Docker:
``` bash
  docker attach [OPTIONS] CONTAINER
```

Podman:
``` bash
  podman attach [OPTIONS] CONTAINER
```

</details>

