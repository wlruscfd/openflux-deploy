# Раскатчик OpenFlux

[English](README.md) | **Русский**

Скрипты для установки OpenFlux server на чистый Debian/Ubuntu или AlmaLinux/RHEL-совместимый VPS: controlplane, PostgreSQL, Nginx, TLS-сертификат и первая exit-нода по желанию. Запускайте их от root на целевом VPS. Вкладка **Деплой** Android-приложения запускает `install.sh` по SSH так же.

## Быстрый старт

```bash
# установка на чистый VPS без вопросов
curl -fsSL https://raw.githubusercontent.com/wlruscfd/openflux-deploy/main/easy-install.sh | sudo bash

# переустановка или обновление на месте (база, token pepper и токен администратора сохраняются)
curl -fsSL https://raw.githubusercontent.com/wlruscfd/openflux-deploy/main/install.sh | sudo bash

# удалить всё, что установил этот репозиторий
curl -fsSL https://raw.githubusercontent.com/wlruscfd/openflux-deploy/main/uninstall.sh | sudo bash
```

`install.sh` задаёт несколько вопросов; на каждый можно ответить заранее переменной окружения. `easy-install.sh` вызывает его с готовыми ответами и печатает адрес панели и токен администратора. `uninstall.sh` требует ввести `DELETE` (или `CONFIRM=yes`) и сохраняет дамп базы, если не задано `NO_BACKUP=y`.

## Место среди репозиториев

| Репозиторий | Связь |
| --- | --- |
| [openflux-server](https://github.com/wlruscfd/openflux-server) | Устанавливается на VPS: `controlplane`, веб-панель и управляемая exit-нода |
| [openflux-app](https://github.com/wlruscfd/openflux-app) | Android-клиент; вкладка «Деплой» запускает `install.sh` по SSH |
| [openflux-transports](https://github.com/wlruscfd/openflux-transports) | Подписанные пакеты транспортов для приложения и узла |

## Что устанавливается

- Системный пользователь `openflux`, `/opt/openflux/{bin,server,web}` и env-файлы `/etc/openflux` с правами `600`.
- Локальная роль и база данных PostgreSQL.
- `openflux-controlplane.service`; по желанию SvelteKit-панель в `openflux-web.service` (иначе остаётся встроенная).
- Nginx и TLS в режиме `domain`, `ip` или `http`; первая exit-нода по желанию в `openflux-nodeagent.service`.

## Сборка и проверка

Собирать нечего: это Bash-скрипты для Linux. Проверьте их синтаксис:

```bash
bash -n install.sh easy-install.sh uninstall.sh
```

## Структура репозитория

| Путь | Назначение |
| --- | --- |
| `install.sh` | Основной установщик и интерактивная/скриптовая переустановка |
| `easy-install.sh` | Автоматическая обёртка: выбирает значения и вызывает `install.sh` |
| `uninstall.sh` | Удаляет службы, файлы, базу и сертификат |
| `docs/install.ru.md` | Полные вопросы, переменные окружения, резервные копии и диагностика |
| `README.md`, `README.ru.md` | Краткий обзор на английском и русском |

## Документация

Подробности — в [docs/install.ru.md](docs/install.ru.md): вопросы установщика, все переменные окружения, резервные копии при переустановке и диагностика. English version: [docs/install.md](docs/install.md).

## Ограничения

- Только Linux VPS; запускать на самой машине от root, а не с рабочей станции по SSH.
- TLS-режим `ip` использует короткоживущие сертификаты Let's Encrypt для IP-адреса, а при неудаче — самоподписанный сертификат; режим `domain` проверен лучше.
- Порты `443`/`80` (или выбранные `HTTPS_PORT`/`CONTROLPLANE_PORT`) должны быть доступны из интернета.
- Удаление не трогает системные пакеты PostgreSQL, Nginx, snapd и git; Go в `/usr/local/go` удаляется только с `REMOVE_GO=y`.

## Лицензия

GNU GPL v3.0 или новее. Тексты: [LICENSE](LICENSE), [COPYRIGHT](COPYRIGHT), [NOTICE](NOTICE).
