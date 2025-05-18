# Конфигурационный файл Dasboot

Конфигурационный файл используется для настройки параметров контейнеризованного запуска приложения через утилиту **Dasboot**. Формат конфига — JSON или YAML (предпочтительно). Ниже приведена полная спецификация полей конфигурации.

## Пример конфигурации

```json
{
  "version": "1.0",
  "cpu_limit": 50,
  "memory_limit": "256m",
  "network": true,
  "strict_mode": false,
  "command": "/bin/app",
  "args": ["--start", "--verbose"],
  "workdir": "/app",
  "dependencies_files": [
    {
      "src": "/home/user/project/config.txt",
      "dest": "/app/config.txt"
    },
    {
      "src": "/usr/local/lib/libexample.so",
      "dest": "/app/lib/"
    }
  ],
  "env_APP_ENV": "production",
  "env_DB_HOST": "localhost"
}

