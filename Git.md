### Перед началом разработки новой фичи:
```bash
git checkout develop
git pull
git checkout -b feature/game-service
```
### После окончания работы над веткой фичи:
```bash
git switch develop
git branch -d feature/game-service
git fetch --prune
```