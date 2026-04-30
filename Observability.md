## Метрики

### Проверка агентов на отдачу метрик:
```
curl -s http://localhost:9113/metrics | grep nginx_
```
```
curl -s http://localhost:9100/metrics | grep node_cpu | head
```
```
curl -s http://localhost:18080/metrics | grep container_cpu | head
```
```
curl -s http://localhost:9187/metrics | grep pg_up
```