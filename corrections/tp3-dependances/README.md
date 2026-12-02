# Correction du TP 3 · Les dépendances

Les fichiers corrigés à la fin du TP 3, rangés comme dans le dépôt, corrections des TP précédents comprises.

| Fichier | Ce qui change |
| --- | --- |
| `app/requirements.txt` | versions corrigées, épinglées |
| `Dockerfile` | `FROM python:3.12` : les versions corrigées ne s'installent plus sous Python 3.8 |
| `.github/dependabot.yml` | Dependabot pour pip, les actions et l'image de base |
| `app/app.py` | requête SQL paramétrée, jours autorisés, `/ping` supprimée, `yaml.safe_load`, plus de debug, `0.0.0.0` justifié par `nosemgrep` |
| `infra/main.tf` | plus d'identifiants dans le provider ; `$PAYMENT_API_KEY` dans le `user_data` |
| `k8s/deployment.yaml` | la clé vient d'un Secret (`secretKeyRef`, `cantine-secrets`) |
| `.gitignore` | `.env` et `gitleaks.json` |
| `.gitleaksignore` | les quatre détections de l'historique, secrets révoqués |
| `.pre-commit-config.yaml` | bonus : le hook gitleaks avant chaque commit |

Trivy ne remonte plus de vulnérabilité critique ou haute dans `app/`. Dependabot s'active aussi dans les réglages du fork (Settings, Code security).

Pour comparer avec votre fichier, puis le reprendre au besoin (commitez votre travail avant) :

```bash
git diff --no-index app/requirements.txt corrections/tp3-dependances/app/requirements.txt
cp corrections/tp3-dependances/app/requirements.txt app/requirements.txt
```

Ce dossier n'est jamais exécuté ni analysé : les workflows ne tournent que depuis `.github/workflows/` à la racine, et les commandes des TP visent `app/`, `infra/` et `k8s/`.
