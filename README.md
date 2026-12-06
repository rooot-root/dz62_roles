# Домашнее задание к занятию 4 «Работа с roles» Кошелев Дмитрий


# Подготовка к выполнению
Необязательно. Познакомьтесь с LightHouse.
Создайте два пустых публичных репозитория в любом своём проекте: vector-role и lighthouse-role.
Добавьте публичную часть своего ключа к своему профилю на GitHub.

#Основная часть
Ваша цель — разбить ваш playbook на отдельные roles.
Задача — сделать roles для ClickHouse, Vector и LightHouse и написать playbook для использования этих ролей.
Ожидаемый результат — существуют три ваших репозитория: два с roles и один с playbook.
Что нужно сделать
Создайте в старой версии playbook файл requirements.yml и заполните его содержимым:
---
  - src: git@github.com:AlexeySetevoi/ansible-clickhouse.git
    scm: git
    version: "1.13"
    name: clickhouse 
При помощи ansible-galaxy скачайте себе эту роль.
Создайте новый каталог с ролью при помощи ansible-galaxy role init vector-role.
На основе tasks из старого playbook заполните новую role. Разнесите переменные между vars и default.
Перенести нужные шаблоны конфигов в templates.
Опишите в README.md обе роли и их параметры. Пример качественной документации ansible role по ссылке.
Повторите шаги 3–6 для LightHouse. Помните, что одна роль должна настраивать один продукт.
Выложите все roles в репозитории. Проставьте теги, используя семантическую нумерацию. Добавьте roles в requirements.yml в playbook.
Переработайте playbook на использование roles. Не забудьте про зависимости LightHouse и возможности совмещения roles с tasks.
Выложите playbook в репозиторий.
В ответе дайте ссылки на оба репозитория с roles и одну ссылку на репозиторий с playbook.

### РЕШЕНИЕ:
# vector-role

Ansible role для установки и настройки [Vector](https://vector.dev) — сборщика логов, отправляющего данные в ClickHouse.

## Требования

- Ansible 2.17+
- Ubuntu 22.04
- Пользователь с `sudo` без пароля (или запуск playbook с `-K`)

## Переменные роли

### defaults/main.yml

| Переменная | Значение по умолчанию | Описание |
|---|---|---|
| `vector_version` | `0.34.0` | Версия Vector (зарезервировано) |
| `vector_config_dir` | `/etc/vector` | Каталог конфигурации |
| `vector_data_dir` | `/var/lib/vector` | Каталог данных |
| `vector_clickhouse_host` | `89.169.128.50` | Хост ClickHouse для sink |
| `vector_clickhouse_port` | `8123` | HTTP-порт ClickHouse |

### vars/main.yml

Служебные переменные (URL репозитория, GPG-ключи) — не предназначены для переопределения.

## Зависимости

Нет. Роль самостоятельно добавляет репозиторий Vector (Datadog) и устанавливает пакет.

## Пример playbook

```yaml
- hosts: vector
  become: true
  roles:
    - vector-role
	
	
# lighthouse-role

Ansible role для установки и настройки [LightHouse](https://github.com/VKCOM/lighthouse) — веб-интерфейса для ClickHouse, раздаваемого через nginx.

## Требования

- Ansible 2.17+
- Ubuntu 22.04
- Пользователь с `sudo` без пароля (или запуск playbook с `-K`)

## Переменные роли

### defaults/main.yml

| Переменная | Значение по умолчанию | Описание |
|---|---|---|
| `lighthouse_archive_url` | `https://github.com/VKCOM/lighthouse/archive/refs/heads/master.tar.gz` | URL архива со статикой |
| `lighthouse_root` | `/var/www/lighthouse` | Каталог для статики |
| `nginx_conf_path` | `/etc/nginx/sites-available/lighthouse.conf` | Путь к конфигу nginx |

### vars/main.yml

Служебные переменные (пути к sites-enabled) — не предназначены для переопределения.

## Зависимости

Роль **самостоятельно устанавливает nginx** как зависимость (в `tasks/main.yml`). Отдельная роль nginx не требуется.

## Пример playbook

```yaml
- hosts: lighthouse
  become: true
  roles:
    - lighthouse-role
```
```
#dz62_roles — Ansible playbook

Playbook для развёртывания трёх сервисов на отдельных хостах:
- **ClickHouse** — аналитическая СУБД (роль `clickhouse` из Ansible Galaxy);
- **Vector** — сборщик логов (роль `vector-role`);
- **LightHouse** — веб-интерфейс для ClickHouse (роль `lighthouse-role`).

---

#
![Задание 1](https://raw.githubusercontent.com/rooot-root/dz62_roles/main/img/1.png)
![Задание 2](https://raw.githubusercontent.com/rooot-root/dz62_roles/main/img/2.png)
![Задание 3](https://raw.githubusercontent.com/rooot-root/dz62_roles/main/img/3.png)