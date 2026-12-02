# Correction du TP 4 · Le pipeline

Les fichiers corrigés à la fin de cette étape, rangés comme dans le dépôt, corrections des étapes précédentes comprises.

| Fichier | Ce qu'il contient |
| --- | --- |
| `.github/workflows/ci.yml` | workflow durci : déclencheurs, permissions minimales, actions épinglées par SHA, jobs de sécurité |
| `Dockerfile` | `FROM python:3.12` ; le durcissement de l'image vient au TP 5 |
| `app/app.py` | requête paramétrée, `/ping` supprimée, `yaml.safe_load`, secrets lus dans l'environnement ; `0.0.0.0` justifié par `nosemgrep` jusqu'au TP 5 |
| `app/requirements.txt` | versions corrigées, épinglées |
| `infra/main.tf` | Terraform corrigé : pas d'identifiants, SSH fermé (SSM), IAM réduit, IMDSv2, chiffrement, secret dans Secrets Manager, bucket privé |
| `k8s/deployment.yaml` | déploiement durci : namespace, Secret, non root, lecture seule, capabilities retirées, seccomp, ressources et sondes ; **mettez votre compte et l'empreinte de votre image à la place de `<compte>` et `<empreinte>`** |
| `.github/dependabot.yml` | Dependabot pour pip, les actions et l'image de base |
| `.gitignore` | `.env` et `gitleaks.json` |
| `.gitleaksignore` | les quatre détections de l'historique, secrets révoqués |
| `.pre-commit-config.yaml` | bonus du TP 1 : le hook gitleaks avant chaque commit |

Le pipeline passe au vert sur une branche propre, et le job `secrets` passe au rouge dès qu'on ajoute un faux secret.

Pour comparer avec votre fichier, puis le reprendre au besoin (commitez votre travail avant) :

```bash
git diff --no-index .github/workflows/ci.yml corrections/tp4-pipeline/.github/workflows/ci.yml
cp corrections/tp4-pipeline/.github/workflows/ci.yml .github/workflows/ci.yml
```

Ce dossier n'est jamais exécuté ni analysé : les workflows ne tournent que depuis `.github/workflows/` à la racine, et les commandes des TP visent `app/`, `infra/` et `k8s/`.
