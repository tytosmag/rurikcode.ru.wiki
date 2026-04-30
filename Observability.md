## Метрики

### Проверка агентов на отдачу метрик:
*nginx_exporter:*
```
curl -s http://localhost:9113/metrics | grep nginx_
```
*node_exporter:*
```
curl -s http://localhost:9100/metrics | grep node_cpu | head
```
*cAdvisor:*
```
curl -s http://localhost:18080/metrics | grep container_cpu | head
```
*postgres_exporter:*
```
curl -s http://localhost:9187/metrics | grep pg_up
```