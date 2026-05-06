## Docker Compose UP

| Режим | Команда | Назначение |
|---|---|---|
| **dev/local** | `docker compose up -d --build` | Локальная разработка, hot reload frontend через Vite |
| **staging-like** | `docker compose -f docker-compose.yml -f docker-compose.staging.yml up -d` | Проверка максимально близко к staging, с staging image/tag/config |
| **production-like** | `docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d` | Проверка максимально близко к production, с production image/tag/config |
| **production-like local build** | `docker compose -f docker-compose.yml -f docker-compose.prod.local.yml up -d --build` | Проверка локального кода в production-стиле до публикации image |


## Docker Compose UP/DOWN
### dev/local
```
docker compose up -d --build
docker compose down
```

### staging-like
```
docker compose -f docker-compose.yml -f docker-compose.staging.yml up -d
docker compose -f docker-compose.yml -f docker-compose.staging.yml down
```

### production-like
```
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
docker compose -f docker-compose.yml -f docker-compose.prod.yml down
```

### production-like local build
```
docker compose -f docker-compose.yml -f docker-compose.prod.local.yml up -d --build
docker compose -f docker-compose.yml -f docker-compose.prod.local.yml down
```

### Рестарт сервисов:
```bash
sudo docker compose restart gateway
sudo docker compose restart nginx_exporter
sudo docker compose restart alloy-agent
sudo docker compose restart node_exporter
sudo docker compose restart cadvisor
sudo docker compose restart postgres_exporter
sudo docker compose restart auth-service
sudo docker compose restart leaderboard-service
sudo docker compose restart game-service
sudo docker compose restart client
sudo docker compose restart db
```

## Nginx
### Проверка конфигурации nginx в контейнере `gateway`
```
sudo docker compose exec gateway nginx -t
```
если всё хорошо, ожидаем ответ:
```
syntax is ok
test is successful
```

## Aloy
### У Aloy нет портов наружу, если требуется проверить Alloy:
```
sudo docker logs rurik_alloy_agent --tail=100
```