# OpenFlux Deploy

**Русский** | [English](README.en.md)

Установщики одной командой для развёртывания [openflux-server](https://github.com/wlruscfd/openflux-server) (`controlplane`, опциональная веб-панель SvelteKit на Bun и первый управляемый выходной узел `openflux-nodeagent`) на Linux VPS.

В семействе OpenFlux этот репозиторий отвечает за установку и удаление серверной части. Клиентское приложение — [openflux-app](https://github.com/wlruscfd/openflux-app), каталог подписанных скриптов — [openflux-transports](https://github.com/wlruscfd/openflux-transports).

## Быстрый старт

Запускайте на целевом VPS от `root`:

```bash
# Интерактивная установка (или переустановка поверх существующей)
curl -fsSL https://raw.githubusercontent.com/wlruscfd/openflux-deploy/main/install.sh -o install.sh && sudo bash install.sh

# Установка без вопросов для чистого VPS (поддержка OPENFLUX_LANG=en)
curl -fsSL https://raw.githubusercontent.com/wlruscfd/openflux-deploy/main/easy-install.sh | sudo bash

# Полное удаление (с резервной копией БД и env в /root/openflux-uninstall-*)
curl -fsSL https://raw.githubusercontent.com/wlruscfd/openflux-deploy/main/uninstall.sh | sudo bash
```

Скрипт `install.sh` можно безопасно запускать повторно: БД PostgreSQL, `CONTROLPLANE_TOKEN_PEPPER` и уже выданные ключи сохраняются, а перед обновлением делается дамп в `/opt/openflux/backups/`.

## Что разворачивается и проверка

- Системный пользователь `openflux`, исходники и бинарники в `/opt/openflux/` (`/opt/openflux/bin/controlplane` и `/opt/openflux/bin/universal-bypass-tool`), конфигурация `/etc/openflux/*.env` (`chmod 600`).
- Локальная БД PostgreSQL и юниты systemd: `openflux-controlplane`, опционально `openflux-web` и `openflux-nodeagent`.
- В режимах `domain` и `ip` — Nginx + TLS (Let's Encrypt через certbot или самоподписанный резерв); в режиме `http` — открытый HTTP без Nginx.
- Локальная проверка синтаксиса скриптов и состояния сервисов на VPS:

```bash
bash -n install.sh easy-install.sh uninstall.sh
systemctl status openflux-controlplane openflux-web openflux-nodeagent
journalctl -u openflux-nodeagent -f
```

## Структура репозитория

| Файл | Назначение |
| --- | --- |
| `install.sh` | Основной установщик (интерактивный и через env-переменные; также вызывается вкладкой **Деплой** в `openflux-app`) |
| `easy-install.sh` | Автоустановка на чистый VPS без вопросов (подбирает порты, при нехватке RAM создаёт swap 2 ГБ) |
| `uninstall.sh` | Удаление сервисов, БД, конфигов Nginx/certbot и правил iptables (`CONFIRM=yes`, `NO_BACKUP=y`, `REMOVE_GO=y`) |
| `docs/install.ru.md`, `docs/install.md` | Подробные параметры, неинтерактивный запуск, структура путей, отладка IP-сертификата и капчи |
| `README.md`, `README.en.md` | Краткий обзор на русском и английском |

## Подробнее и ограничения

- Полное описание переменных окружения, переустановки и диагностики см. в [руководстве по установке](docs/install.ru.md).
- Поддерживаются только `root` на Debian/Ubuntu и семействах AlmaLinux/RHEL; `easy-install.sh` проверяет наличие не менее `2500 МБ` на диске под `/opt`.
- Короткоживущие IP-сертификаты Let's Encrypt менее стабильны, чем доменные; при сбое выпуска `install.sh` автоматически откатывается на самоподписанный сертификат. Режим `http` передаёт админ-токен в открытом виде.

## Лицензия

GNU General Public License v3.0 or later. См. [LICENSE](LICENSE), [COPYRIGHT](COPYRIGHT) и [NOTICE](NOTICE).
