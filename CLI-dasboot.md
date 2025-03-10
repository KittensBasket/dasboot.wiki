# Системные команды


## Узнать версию dasboot
``` bash
 dasboot --version 
```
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


## Help по dasboot
``` bash
 dasboot --help
```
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


## Help по команде
``` bash
dasboot <command> --help
```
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
# Работа с контейнером
## Создать и запустить контейнер
```bash
dasboot run
```
### Описание
> Создаёт и запускает контейнер из стандартного образа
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



## Создать контейнер по DasbootFile
```bash
dasboot build <name_image> <path-to-DasbootFile>
```
### Описание
> Создаёт контейнер из описания файла DasbootFile. <name_image> - указание имени образа.
<details>
  <summary>Примеры команды в Docker и Podman</summary>

Docker:
``` bash
 docker build -t <image-name>:<tag> <path-to-Dockerfile>
```

Podman:
``` bash
 podman build <path-to-Dockerfile>
```

</details>



## Запустить контейнер
```bash
dasboot start [OPTIONS] CONTAINER
```
### Описание
> Запускает контейнер по имени или по id в зависимости от указанных options.
### OPTIONS (Флаги)
> -n , --name=
> 
> Флаг для указания имени
>
> -i , --id=
>
> Флаг для указания id контейнера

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



## Остановить работу контейнера
```bash
dasboot stop [OPTIONS] CONTAINER
```
### Описание
> Останавливает работу контейнера. Можно указать как имя контейнера, так и его id (см. options).
### OPTIONS (Флаги)
> -n , --name=
> 
> Флаг для указания имени
>
> -i , --id=
>
> Флаг для указания id контейнера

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




## Показать список контейнеров
```bash
dasboot ps [OPTIONS]
```
### Описание
> Выводит список контейнеров.
### OPTIONS (Флаги)
> -a 
>
> Вывод списка всех контейнеров, включая остановленные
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


## Показать информацию о контейнере
```bash
dasboot info [OPTIONS] CONTAINER
```
### Описание
> Отображает информацию относящуюся к текущему состоянию контейнера.
### OPTIONS (Флаги)
> -n , --name=
> 
> Флаг для указания имени
>
> -i , --id=
>
> Флаг для указания id контейнера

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




## Удалить контейнер
```bash
dasboot rm [OPTIONS]
```
### Описание
> Удаляет контейнер по имени или его id, в зависимости от указанных options.
### OPTIONS (Флаги)
> -n , --name=
> 
> Флаг для указания имени
>
> -i , --id=
>
> Флаг для указания id контейнера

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




## Войти в контейнер
```bash
dasboot exec [OPTIONS] CONTAINER
```
### Описание
### OPTIONS (Флаги)
> -n , --name=
> 
> Флаг для указания имени
>
> -i , --id=
>
> Флаг для указания id контейнера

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