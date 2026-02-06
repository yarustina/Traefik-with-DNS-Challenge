Готовый минимальный стек Traefik v3 + ACME DNS-01 challenge (wildcard-сертификат) + fallback (nginx) для “поймать всё остальное”, если поддомен/роутер не описан.

### В проекте используются:

- traefik как reverse-proxy + автоматический выпуск TLS через Let’s Encrypt DNS-01.

- file provider (dynamic.yml) для маршрутизации/мидлварей.

- docker provider для доступа к API/Dashboard и контейнерным сервисам.

- nginx fallback-endpoint (страница/ответ на неизвестные хосты).

### Как это работает

- весь HTTP (80) автоматически редиректится в HTTPS (443).

- traefik получает сертификат через DNS challenge (можно wildcard *.YOUR_DOMAIN).

- dashboard Traefik поднимается как роутер через labels и ограничивается whitelist’ом.

### dynamic.yml содержит:

- пример роутера example_service.

- catchall-web и catchall-websecure на fallback-service.

- middleware rate-limit.

- пример whitelist (сейчас не подключён к роутерам в dynamic.yml, подключается отдельно к dashboard через labels).

### Требования:

- docker + docker compose v2.

- домен(ы) с доступом к DNS-провайдеру (API-токен).

- внешняя docker-сеть "proxy".

### Подготовь .env и сеть:
Создай сеть:

```bash
docker network create proxy
```

Заполни .env:
```bash
YOUR_PROVIDER=
YOUR_EMAIL=
DASHBOARD_TRAEFIK=
YOUR_DOMAIN=
IP_FOR_DASHBOARD_ACCESS=
PROVIDER_API_TOKEN=
YOUR_WHITELIST=
```

### DNS provider: токен и переменные окружения
Traefik для DNS-01 использует конкретные env-переменные для каждого провайдера (у Cloudflare это одно, у Route53 другое и т.д.).

У тебя в compose сейчас:
```bash
environment:
  - PROVIDER_API_TOKEN=${PROVIDER_API_TOKEN}
```
Это не универсальное имя для Traefik. Для реальной работы тебе нужно:
- выбрать YOUR_PROVIDER (как ожидает Traefik).
- передать правильные переменные окружения для этого провайдера (например, CF_DNS_API_TOKEN, DO_AUTH_TOKEN, и т.п.).

Если ты уже знаешь своего провайдера — просто замени PROVIDER_API_TOKEN=... на нужную переменную, которую требует Traefik для твоего DNS.

### Пути (volumes) — обязательно заменить
В compose сейчас стоят заглушки /your/path/.... 

Замени их на реальные пути на сервере, например:

/srv/traefik/letsencrypt → хранение acme.json

/srv/traefik/config → dynamic.yml

/srv/traefik/logs → access.log / логи

Пример:
```bash
volumes:
  - "/srv/traefik/letsencrypt:/letsencrypt"
  - "/srv/traefik/config:/config"
  - "/srv/traefik/logs:/var/log/traefik"
```
И положи dynamic.yml в /srv/traefik/config/dynamic.yml.

### Запуск
Подготовка директории:
```bash
mkdir -p /srv/traefik/{letsencrypt,config,logs}
```
```bash
cp dynamic.yml /srv/traefik/config/dynamic.yml
```
Создание файла для ACME-хранилища и права:
```bash
touch /srv/traefik/letsencrypt/acme.json
```
```bash
chmod 600 /srv/traefik/letsencrypt/acme.json
```

Запуск контейнеров:
```bash
docker compose up -d
```
Проверка:
```bash
docker compose ps
```
```bash
docker logs -f traefik
```

### Dashboard Traefik
Dashboard публикуется по хосту из .env:
```bash
DASHBOARD_TRAEFIK=traefik.example.com
```
И защищён whitelist’ом из middleware:
```bash
traefik.http.routers.traefik.middlewares=lb-whitelist
traefik.http.middlewares.lb-whitelist.ipallowlist.sourcerange=...
```

### Маршрутизация сервисов (dynamic.yml)
Как подключить свой сервис:
- чтобы сервис был доступен через Traefik он должен быть в сети "proxy".
- в dynamic.yml добавь свой service (по аналогии с example_service).

Пример:
```bash
http:
  routers:
    myapp:
      entryPoints: [websecure]
      rule: "Host(`myapp.example.com`)"
      service: myapp
      tls:
        certResolver: le


  services:
    myapp:
      loadBalancer:
        servers:
          - url: "http://myapp:8080"
```

### Rate limit и catch-all
catchall-web и catchall-websecure ловят любые хосты/пути и отдают fallback-service.
На них включён rate-limit:
```bash
average: 5
burst: 20
```
Если хочешь “жёстче/мягче” — меняй эти числа в dynamic.yml.

### Полезные команды
Просмотр логов:
```bash
docker logs -f traefik
```
Перезапуск Traefik (если менял compose/env/команду):
```bash
docker compose up -d --force-recreate traefik
```
Проверка, что Traefik видит конфиги/роутеры:
```bash
docker exec -it traefik sh -lc 'traefik version'
```
```bash
docker exec -it traefik sh -lc 'ls -la /config'
```

### Troubleshooting
1) Сертификат не выпускается (DNS-01)
Возможные причины:
- неправильный YOUR_PROVIDER (имя провайдера для Traefik).
- не те env-переменные для токена/ключей DNS.
- токен без прав на управление DNS-записями.
- DNS долго “пропагируется” (у тебя delaybeforechecks=30s — можно увеличить).
Смотри логи:
```bash
docker logs -f traefik | egrep -i 'acme|error|dns|challenge'
```
2) Dashboard не открывается
- проверь DASHBOARD_TRAEFIK и DNS A/AAAA запись.
- проверь whitelist (твой IP должен попадать в разрешённые).
- проверь, что 443 открыт снаружи и контейнер слушает порты.
3) Переменные не подставились.
Проверь:
```bash
docker compose config
```
Если там остались ${...} — значит переменной нет в .env или она пустая.
