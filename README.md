# Ansible Role: lighthouse-role

Устанавливает Nginx, разворачивает статику [VKCOM LightHouse](https://github.com/VKCOM/lighthouse) и настраивает прокси `/clickhouse/` на ClickHouse (обход CORS в браузере).

## Требования

- Ubuntu
- Доступ к GitHub для загрузки архива LightHouse
- Работающий ClickHouse (для прокси)

## Зависимости

Роль устанавливает **Nginx** и **unzip** самостоятельно — отдельная роль nginx не требуется.

## Переменные роли

### defaults/main.yml

| Переменная | По умолчанию | Описание |
|------------|--------------|----------|
| `lighthouse_archive_url` | GitHub master.zip | URL архива LightHouse |
| `lighthouse_archive_dest` | `/tmp/lighthouse.zip` | Путь загрузки архива |
| `lighthouse_web_root` | `/var/www/html/lighthouse-master` | Корень статики |
| `clickhouse_proxy_url` | `http://127.0.0.1:8123` | Backend ClickHouse для Nginx |
| `lighthouse_nginx_site_available` | `/etc/nginx/sites-available/lighthouse` | Конфиг сайта |
| `lighthouse_nginx_site_enabled` | `/etc/nginx/sites-enabled/lighthouse` | Symlink enabled |

### vars/main.yml

| Переменная | Описание |
|------------|----------|
| `lighthouse_packages` | Список пакетов (`nginx`, `unzip`) |

## Пример использования

```yaml
- hosts: lighthouse
  become: true
  roles:
    - role: lighthouse-role
      vars:
        clickhouse_proxy_url: "http://10.0.0.1:8123"
```

## Теги

```yaml
roles:
  - role: lighthouse-role
    tags: lighthouse
```

## Лицензия

MIT
