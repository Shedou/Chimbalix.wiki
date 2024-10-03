## Проблема (systemd) ‐ Failed to start accounts‐daemon.service

Система загружается некорректно в режиме systemd с последней ошибкой: "Failed to start accounts-daemon.service".\
Проблема вызвана недоработкой в программе установки дистрибутива.

Проблеме подвержены:\
`- Chimbalix 24.1 Pre7 - 24.3`

Исправлено в:\
`- Chimbalix 24.4 Alphachi`

Решение проблемы состоит в удалении следующих файлов после завершения установки системы:\
`/etc/systemd/system-generators/systemd-fstab-generator`\
`/etc/systemd/system-generators/systemd-gpt-auto-generator`

Команда для удаления файлов вручную через терминал:\
`sudo rm -f /etc/systemd/system-generators/systemd-fstab-generator /etc/systemd/system-generators/systemd-gpt-auto-generator`