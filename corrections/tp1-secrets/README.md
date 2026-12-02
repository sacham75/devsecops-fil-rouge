# Correction du TP 1 · Les secrets

Les fichiers corrigés à la fin du TP 1, rangés comme dans le dépôt, corrections des TP précédents comprises.

| Fichier | Ce qui change |
| --- | --- |
| `app/app.py` | `SECRET_KEY` et `PAYMENT_API_KEY` lues dans les variables d'environnement |
| `Dockerfile` | plus de `ENV PAYMENT_API_KEY` |
| `infra/main.tf` | plus d'identifiants dans le provider ; `$PAYMENT_API_KEY` dans le `user_data` |
| `k8s/deployment.yaml` | la clé vient d'un Secret (`secretKeyRef`, `cantine-secrets`) |
| `.gitignore` | `.env` et `gitleaks.json` |
| `.gitleaksignore` | les quatre détections de l'historique, secrets révoqués |
| `.pre-commit-config.yaml` | bonus : le hook gitleaks avant chaque commit |

Gitleaks ne trouve plus rien dans les fichiers. Dans l'historique, il ne trouve plus que les quatre détections listées dans `.gitleaksignore` : le secret reste dans les anciens commits, d'où la révocation.

Pour comparer avec votre fichier, puis le reprendre au besoin (commitez votre travail avant) :

```bash
git diff --no-index app/app.py corrections/tp1-secrets/app/app.py
cp corrections/tp1-secrets/app/app.py app/app.py
```

Ce dossier n'est jamais exécuté ni analysé : les workflows ne tournent que depuis `.github/workflows/` à la racine, et les commandes des TP visent `app/`, `infra/` et `k8s/`.
