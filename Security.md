## UFW
### Открываем порты только для monitoring-сервера
*На app-сервере/контейнере лучше не открывать эти порты всему миру*

Пример:
```
ufw allow from 192.168.1.50 to any port 9100 proto tcp
ufw allow from 192.168.1.50 to any port 8080 proto tcp
ufw allow from 192.168.1.50 to any port 9187 proto tcp
ufw allow from 192.168.1.50 to any port 9113 proto tcp
ufw allow from 192.168.1.50 to any port 12345 proto tcp
```
*где 192.168.1.50 → monitoring CT*  

Проверить:
```
ufw status numbered
```