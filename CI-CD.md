### Общий план настройки CI/CD:
- Этап 1 — JOB 1: CHECKS:
```
- checkout
- setup node 20
- npm ci в auth-service
- npm ci в leaderboard-service
- npm ci в game-service
- npm ci в client
- npm run build в client
- upload artifact client/dist
```
- Этап 2 — JOB 2: DOCKER BUILD & PUSH:
```
Собираем и пушим 4 образа в GitHub Container Registry:
- ghcr.io/tytosmag/rurikcode.ru/auth-service
- ghcr.io/tytosmag/rurikcode.ru/leaderboard-service
- ghcr.io/tytosmag/rurikcode.ru/game-service
- ghcr.io/tytosmag/rurikcode.ru/client
```
- Этап 3 — JOB 3: SECURITY SCAN:
```
- npm audit для каждого сервиса
- CodeQL для JS/TS
- Trufflehog для поиска секретов
```
- Этап 4 — JOB 4: DEPLOY TO STAGING
- Этап 5 — JOB 5: DEPLOY TO PRODUCTION
- Этап 6 — JOB 6: NOTIFICATIONS