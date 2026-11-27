
## Lancer l'environnement
```bash
git clone <url-du-depot>
cd <nom-du-depot>
docker compose up -d --build
```
Puis ouvrir http://localhost:8888

## Exécuter un script
```bash
docker compose exec dev python test_env.py
```
## Utilisation (VS Code + Dev Containers)
1. Installer l'extension **Dev Containers** dans VS Code
2. Ouvrir le projet : `code .`
3. Cliquer sur **Reopen in Container**
   → le conteneur démarre automatiquement ( pas besoin de docker compose up)
