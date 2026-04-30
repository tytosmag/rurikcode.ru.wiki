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
docker logs rurik_alloy_agent --tail=100
```