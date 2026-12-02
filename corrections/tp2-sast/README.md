# Correction du TP 2 · L'analyse statique

Les fichiers corrigés à la fin du TP 2, rangés comme dans le dépôt, corrections des TP précédents comprises.

| Fichier | Ce qui change |
| --- | --- |
| `app/app.py` | requête SQL paramétrée, jours autorisés, `/ping` supprimée, `yaml.safe_load`, plus de debug, `0.0.0.0` justifié par `nosemgrep` |
| `Dockerfile` | plus de `ENV PAYMENT_API_KEY` |
| `infra/main.tf` | plus d'identifiants dans le provider ; `$PAYMENT_API_KEY` dans le `user_data` |
| `k8s/deployment.yaml` | la clé vient d'un Secret (`secretKeyRef`, `cantine-secrets`) |
| `.gitignore` | `.env` et `gitleaks.json` |
| `.gitleaksignore` | les quatre détections de l'historique, secrets révoqués |
| `.pre-commit-config.yaml` | bonus : le hook gitleaks avant chaque commit |

Semgrep (p/python, p/flask) ne remonte plus rien sur `app/`. `0.0.0.0` reste, avec sa justification : l'application tourne dans un conteneur (au TP 5, gunicorn la sert et `app.run` passe à `127.0.0.1`).

Pour comparer avec votre fichier, puis le reprendre au besoin (commitez votre travail avant) :

```bash
git diff --no-index app/app.py corrections/tp2-sast/app/app.py
cp corrections/tp2-sast/app/app.py app/app.py
```

Ce dossier n'est jamais exécuté ni analysé : les workflows ne tournent que depuis `.github/workflows/` à la racine, et les commandes des TP visent `app/`, `infra/` et `k8s/`.
