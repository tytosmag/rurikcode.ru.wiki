### Перед началом разработки новой фичи:
```bash
git checkout develop
git pull
git checkout -b feature/game-service
```
### После окончания работы над веткой фичи:
```bash
git branch -d feature/leaderboard-service
git fetch --prune
```