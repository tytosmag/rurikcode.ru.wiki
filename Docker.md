### Проверка конфигурации nginx в контейнере `gateway`
```
sudo docker compose exec gateway nginx -t
```
если всё хорошо, ожидаем ответ:
```
syntax is ok
test is successful
```
