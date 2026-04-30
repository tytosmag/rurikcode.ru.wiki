## Docker Compose
### Останавливаем docker-compose:
```bash
sudo docker-compose down
```
### Полный сброс данных (ключ -v удаляет данные Postgres)
```bash
sudo docker-compose down -v
```
### Обычный запуск docker-compose:
```bash
sudo docker-compose up
```
### Запуск в фоновом режиме (-d), предварительно пересобрав образы (--build):
```bash
sudo docker-compose up --build -d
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