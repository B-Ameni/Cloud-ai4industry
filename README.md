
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
