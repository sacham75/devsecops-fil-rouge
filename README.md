# Cantine · projet fil rouge du cours DevSecOps

Cantine est une petite API Flask qui sert les menus d'une cantine scolaire. Elle est livrée avec tout ce qui la fabrique et la déploie : un Dockerfile, un workflow GitHub Actions, du Terraform pour AWS et un manifeste Kubernetes.

**Ce projet est volontairement vulnérable.** Chaque fichier contient des failles, que vous allez trouver puis corriger, maillon par maillon, pendant le cours.

> **Règle d'or.** Le dépôt contient de faux secrets et du code dangereux à des fins pédagogiques. Ne déployez jamais ce projet sur un compte réel, n'installez ni ne construisez jamais la branche `pr-malveillante`, et n'attaquez que votre propre environnement local.

## Contenu

| Maillon | Fichier |
| --- | --- |
| Code | `app/app.py`, `tests/test_app.py` |
| Dépendances | `app/requirements.txt` |
| Build | `.github/workflows/ci.yml` |
| Artefact | `Dockerfile` |
| Infrastructure | `infra/main.tf` |
| Déploiement et exécution | `k8s/deployment.yaml` |

## Votre main et les corrections

- Le `main` de votre fork est votre espace de travail : faites les TP **un après l'autre**, dans l'ordre. Chaque TP repart de ce que vous avez corrigé au précédent. Tout cet énoncé est aussi dans le README de votre fork : copiez les commandes de là plutôt que du tableau.
- Après chaque TP, sa correction est ajoutée au `main` du dépôt d'origine, dans un dossier `corrections/`. Chaque dossier reprend l'arborescence du dépôt et contient les fichiers corrigés à la fin du TP, corrections précédentes comprises : si vous êtes en retard, repartez du dernier.

  | TP | Dossier |
  | --- | --- |
  | TP 1 · Les secrets | `corrections/tp1-secrets/` |
  | TP 2 · L'analyse statique | `corrections/tp2-sast/` |
  | TP 3 · Les dépendances | `corrections/tp3-dependances/` |
  | TP 4 · Le pipeline | `corrections/tp4-pipeline/` |
  | TP 5 · L'image, le SBOM et la signature | `corrections/tp5-image/` |
  | Atelier · Défense | `corrections/atelier/` |
  | TP 6 · Le cluster | `corrections/tp6-cluster/` |

- Pour la récupérer : `git pull --no-edit upstream main` (le remote `upstream` s'ajoute au TP 0), ou le bouton **Sync fork** sur la page de votre fork, puis `git pull`. Vous ne modifiez jamais `corrections/` : il n'y a pas de conflit. L'option `--no-edit` évite que Git ouvre un éditeur pour le message de fusion. Commitez votre travail avant.
- Pour vous en servir : comparez avec votre fichier, puis, au besoin, copiez le fichier corrigé à sa place (la même commande `cp` marche sous PowerShell) :
  ```bash
  git diff --no-index .github/workflows/ci.yml corrections/tp4-pipeline/.github/workflows/ci.yml
  cp corrections/tp4-pipeline/.github/workflows/ci.yml .github/workflows/ci.yml
  ```
- Les workflows rangés dans `corrections/` ne s'exécutent pas : GitHub ne lit que `.github/workflows/` à la racine.
- Les corrections du TP 5, de l'atelier et du TP 6 contiennent le compte GitHub du formateur (image du manifeste, politique Kyverno, CODEOWNERS) : remplacez-le par le vôtre.

## Sommaire

- [Les outils](#les-outils)
- [TP 0 · Prise en main (séance 1, 25 min)](#tp-0--prise-en-main-séance-1-25-min)
- [TP 1 · Les secrets (séance 2, 20 min)](#tp-1--les-secrets-séance-2-20-min)
- [TP 2 · L'analyse statique du code (séance 2, 20 min)](#tp-2--lanalyse-statique-du-code-séance-2-20-min)
- [TP 3 · Les dépendances et la priorisation (séance 2, 18 min)](#tp-3--les-dépendances-et-la-priorisation-séance-2-18-min)
- [TP 4 · Durcir le pipeline (séance 3, 38 min)](#tp-4--durcir-le-pipeline-séance-3-38-min)
- [TP 5 · Durcir l'image, SBOM et signature (séance 4, 48 min)](#tp-5--durcir-limage-sbom-et-signature-séance-4-48-min)
- [Atelier · Partie attaque (séance 5, 45 min, en équipes de 3 ou 4)](#atelier--partie-attaque-séance-5-45-min-en-équipes-de-3-ou-4)
- [Atelier · Partie défense (séance 6, 60 min, mêmes équipes)](#atelier--partie-défense-séance-6-60-min-mêmes-équipes)
- [TP 6 · Le cluster dit non (séance 7, 35 min)](#tp-6--le-cluster-dit-non-séance-7-35-min)
- [Dépannage](#dépannage)

---

## Les outils

Tous les outils de sécurité tournent dans des conteneurs. Les versions sont figées par le formateur (on épingle, c'est le sujet du cours) : utilisez exactement ces tags. Dans le pipeline (TP 4), épinglez-les en plus par empreinte (`@sha256:…`) : une empreinte, contrairement à un tag, ne peut pas être déplacée.

| Outil | Rôle | Image |
| --- | --- | --- |
| gitleaks | Secrets | `ghcr.io/gitleaks/gitleaks:v8.30.1` |
| Semgrep | Analyse statique du code (SAST) | `semgrep/semgrep:1.185.0` |
| Trivy | Dépendances, images, configuration, SBOM | `aquasec/trivy:0.76.2` |
| Hadolint | Bonnes pratiques Dockerfile | `hadolint/hadolint:v2.15.1` |
| Checkov | Configuration Terraform et Kubernetes | `bridgecrew/checkov:3.4.5` |
| cosign | Signature et vérification des images | `ghcr.io/sigstore/cosign/cosign:v3.1.4` |

Sur votre poste : Docker, Git, kind (version de référence : v0.33.0, Kubernetes 1.37), kubectl et Helm. Kyverno (1.20.0, chart Helm 3.10.0) s'installe au TP 6.

Les commandes marchent telles quelles sous macOS, sous Linux ou WSL, et sous Windows PowerShell. Deux exceptions, signalées là où elles servent : `grep` s'écrit `Select-String` sous PowerShell, et `>` y écrit le fichier en UTF-16 (TP 6). Si vous retapez une commande `docker run`, gardez les guillemets autour de tout le volume (`-v "$(pwd):/repo"`) : écrit `-v "$(pwd)":/repo`, PowerShell coupe l'argument en deux et Docker répond « invalid reference format ».

---

## TP 0 · Prise en main (séance 1, 25 min)

1. Avec votre compte GitHub personnel, forkez le dépôt https://github.com/PaulBoiss/devsecops-fil-rouge (l'adresse est aussi au tableau), **en décochant « Copy the main branch only »** (l'atelier de la séance 5 utilise une autre branche), puis clonez **votre** fork.
   Ajoutez ensuite le dépôt d'origine comme second remote, `upstream`, en lecture seule. Il servira à récupérer les corrections publiées après chaque TP, sans refaire de fork :
   ```bash
   git remote add upstream https://github.com/PaulBoiss/devsecops-fil-rouge.git
   git remote -v
   ```
   `origin` est votre fork (vous y poussez), `upstream` le dépôt d'origine (vous n'y poussez jamais).
2. Vérifiez votre environnement : `docker run hello-world`, `kind version`, `kubectl version --client`, `helm version`.
3. Téléchargez les images des outils (`docker pull ...` pour chaque ligne du tableau).
4. Lancez l'application :
   ```bash
   docker build -t cantine:v1 .
   docker run --rm -p 5000:5000 cantine:v1
   ```
   Puis ouvrez `http://localhost:5000/health` et `http://localhost:5000/menus?day=lundi`.
5. Lisez `app/app.py`, `Dockerfile` et `.github/workflows/ci.yml`. Notez **trois choses qui vous inquiètent**. On les comparera aux outils dans les prochaines séances.

**Critère de réussite** : l'application répond, `git remote -v` montre `origin` et `upstream`, les images d'outils sont présentes en local, vous avez votre liste de trois inquiétudes.

---

## TP 1 · Les secrets (séance 2, 20 min)

1. Cherchez les secrets dans les fichiers actuels :
   ```bash
   docker run --rm -v "$(pwd):/repo" ghcr.io/gitleaks/gitleaks:v8.30.1 dir -v /repo
   ```
2. Cherchez maintenant dans **tout l'historique Git** :
   ```bash
   docker run --rm -v "$(pwd):/repo" ghcr.io/gitleaks/gitleaks:v8.30.1 git -v /repo
   ```
   Si Git refuse de lire le dépôt (« dubious ownership »), ajoutez `-e GIT_CONFIG_PARAMETERS="'safe.directory=*'"` après `--rm`.
3. Questions :
   - Combien de secrets trouvez-vous dans les fichiers ? Dans l'historique ?
   - Relisez les fichiers vous-mêmes : gitleaks a-t-il trouvé tous les secrets ?
   - Le fichier `.env` a été supprimé dans un commit suivant. Pourquoi le secret est-il toujours exposé ?
   - Vous êtes le développeur qui a poussé ce `.env` sur un dépôt public. Écrivez, dans l'ordre, les quatre actions à mener.
4. Retirez les secrets de **tous** les fichiers, y compris ceux que l'outil n'a pas signalés, sans toucher au reste pour l'instant (les autres failles de ces fichiers seront traitées plus tard) :
   - `app.py` lit `SECRET_KEY` et `PAYMENT_API_KEY` dans les variables d'environnement (`os.environ`) ;
   - `Dockerfile` : supprimez la ligne `ENV PAYMENT_API_KEY=...` ;
   - `infra/main.tf` : supprimez `access_key` et `secret_key` du provider, et remplacez la clé du `user_data` par `$PAYMENT_API_KEY` ;
   - `k8s/deployment.yaml` : remplacez la valeur en clair par une référence à un Secret (`valueFrom.secretKeyRef`, nom `cantine-secrets`, clé `PAYMENT_API_KEY`).

   Ajoutez `.env` au `.gitignore`.
5. On considère que les secrets ont été révoqués chez leurs fournisseurs. Les détections de l'historique restent. Relancez gitleaks sur l'historique en écrivant un rapport, **avec l'option `--redact`** (sans elle, le rapport contiendrait les secrets en clair, dans votre dépôt) :
   ```bash
   docker run --rm -v "$(pwd):/repo" ghcr.io/gitleaks/gitleaks:v8.30.1 git --redact --report-path /repo/gitleaks.json /repo
   ```
   Copiez l'empreinte (`Fingerprint`) de chaque détection **historique** dans un fichier `.gitleaksignore`, une par ligne, précédée d'un commentaire `# révoqué le <date>`. Relancez : seuls des secrets nouveaux doivent désormais être signalés. Ajoutez `gitleaks.json` au `.gitignore` : il ne doit jamais être commité.
6. Bonus : installez le framework `pre-commit` et ajoutez le hook gitleaks, pour que le secret soit bloqué **avant** le commit.

**Critère de réussite** : `gitleaks dir` ne remonte plus rien ; `gitleaks git` ne remonte que ce qui est listé dans `.gitleaksignore` ; vous savez expliquer pourquoi l'historique reste un problème.

---

## TP 2 · L'analyse statique du code (séance 2, 20 min)

1. Lancez Semgrep sur le code de l'application :
   ```bash
   docker run --rm -v "$(pwd):/src" semgrep/semgrep:1.185.0 semgrep scan --config p/python --config p/flask /src/app
   ```
2. Pour chaque résultat, remplissez le tableau :

   | Ligne | Règle | Vrai ou faux positif ? | Gravité selon vous | Correction proposée |
   | --- | --- | --- | --- | --- |

3. Corrigez au minimum l'injection SQL de `/menus` et l'injection de commande de `/ping`. Pour `/ping`, demandez-vous d'abord si la route doit exister. Si vous jugez un résultat acceptable dans son contexte, documentez la décision dans le code : `# nosemgrep: <identifiant-de-la-règle>` en fin de ligne, et un commentaire qui la justifie.
4. Relancez Semgrep : les deux résultats doivent avoir disparu.
5. Question : Semgrep a-t-il trouvé les trois inquiétudes de votre TP 0 ? Qu'est-ce qu'un outil de SAST ne peut pas voir ?
6. Bonus : installez l'extension VS Code **Semgrep** (éditeur : Semgrep, sans compte), lancez la commande « Semgrep: Scan all files in workspace » et ouvrez `app/app.py` : ce qui reste à corriger apparaît souligné dans le fichier, avant même le commit (même idée pour les dépendances et la configuration avec l'extension **Aqua Trivy**, éditeur : Aqua Security).

**Critère de réussite** : plus d'injection SQL ni d'injection de commande dans le rapport ; le tableau de tri est rempli.

---

## TP 3 · Les dépendances et la priorisation (séance 2, 18 min)

1. Analysez les dépendances :
   ```bash
   docker run --rm -v "$(pwd):/src" aquasec/trivy:0.76.2 fs --scanners vuln /src/app
   ```
2. Prenez les **cinq** vulnérabilités les plus graves selon le CVSS. Pour chacune, cherchez :
   - son score EPSS sur `https://www.first.org/epss/` (probabilité d'exploitation dans les 30 jours) ;
   - sa présence dans le catalogue KEV de la CISA (`https://www.cisa.gov/known-exploited-vulnerabilities-catalog`) ;
   - s'il existe une version corrigée ;
   - si le code de Cantine utilise réellement la fonction vulnérable.
3. Classez-les dans l'ordre où vous les corrigeriez. Votre ordre est-il le même que celui du CVSS ? Pourquoi ?
4. Mettez à jour `requirements.txt` vers des versions corrigées et relancez Trivy. Vérifiez ensuite que l'application démarre encore : reconstruisez l'image et relancez-la comme au TP 0. Pour que les nouvelles versions s'installent, remplacez `FROM python:3.8` par `FROM python:3.12` dans le Dockerfile (le durcissement complet de l'image viendra au TP 5). Question : qu'est-ce que cela vous apprend sur un environnement en fin de vie ?
5. Dans les paramètres de votre fork, activez **Dependabot alerts** et **Dependabot security updates**.

**Critère de réussite** : plus aucune vulnérabilité critique ou haute dans les dépendances ; un classement justifié des cinq vulnérabilités.

---

## TP 4 · Durcir le pipeline (séance 3, 38 min)

Point de départ : `.github/workflows/ci.yml`, et la liste des failles trouvées pendant l'activité.

1. Réécrivez le workflow pour qu'il respecte ces règles :
   - déclencheur `pull_request` (et `push` sur `main`), plus jamais `pull_request_target` avec le code de la PR ;
   - `permissions: contents: read` au niveau du workflow, et des droits supplémentaires seulement dans le job qui en a besoin ;
   - aucun secret au niveau global ; aucune commande qui affiche des variables ;
   - aucune expression `${{ github.event... }}` directement dans un `run` : passez par une variable d'environnement de l'étape ;
   - toutes les actions épinglées par empreinte complète (SHA de 40 caractères), avec la version en commentaire ;
   - plus de `curl | bash`, plus de `|| true` sur les tests ;
   - supprimez l'étape « Build et push » : on la refait proprement au TP 5.
2. Ajoutez trois jobs qui s'exécutent sur chaque pull request :
   - `secrets` : gitleaks sur l'historique (pensez à `fetch-depth: 0` dans le checkout) ;
   - `sast` : Semgrep, qui fait échouer le job si une règle de gravité `ERROR` est trouvée ;
   - `sca` : Trivy sur les dépendances, qui échoue sur les vulnérabilités `CRITICAL` et `HIGH` ayant un correctif (`--severity CRITICAL,HIGH --ignore-unfixed --exit-code 1`).
3. Activez les Actions de votre fork (onglet **Actions** : elles sont désactivées par défaut sur un fork). Poussez sur une branche, ouvrez une pull request **dans votre fork** (vérifiez que la base est votre `main`, pas le dépôt d'origine), vérifiez que les jobs tournent.
4. Preuve : réintroduisez volontairement un faux secret dans une nouvelle branche ; le job `secrets` doit échouer.
5. Bonus : analysez vos workflows avec zizmor 1.33.1 (`uvx zizmor@1.33.1 .github/workflows` ou `pipx run --spec zizmor==1.33.1 zizmor .github/workflows`) et corrigez ce qu'il remonte.

Aide pour épingler : la page de chaque action sur GitHub donne le SHA du commit de chaque version (onglet « Releases » ou « Tags »).

**Critère de réussite** : un pipeline vert sur votre branche corrigée, rouge quand on ajoute un secret.

---

## TP 5 · Durcir l'image, SBOM et signature (séance 4, 48 min)

### Partie 1 · L'image (20 min)

1. Analysez le Dockerfile actuel :
   ```bash
   docker run --rm -v "$(pwd):/src" hadolint/hadolint:v2.15.1 hadolint /src/Dockerfile
   ```
2. Mesurez l'image vulnérable. Votre Dockerfile a changé aux TP 1 et 3 : construisez la version du premier commit, extraite à côté de votre dépôt :
   ```bash
   git worktree add ../cantine-v1 $(git rev-list --max-parents=0 HEAD)
   docker build -t cantine:v1 ../cantine-v1
   docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.76.2 image --severity CRITICAL,HIGH cantine:v1
   docker history --no-trunc cantine:v1 | grep -i key
   ```
   Notez le nombre de vulnérabilités hautes et critiques, la taille de l'image, et ce que montre `docker history`. Sous PowerShell, remplacez `grep -i key` par `Select-String key`.
3. Réécrivez le Dockerfile :
   - deux étapes (multi-stage) : une étape qui installe les dépendances, une étape finale minimale ;
   - image de base `python:3.12-slim` (ou plus récente), épinglée par empreinte ;
   - `COPY` uniquement de ce qui est utile, et un fichier `.dockerignore` (`.git`, `.env`, `tests`, `infra`, `k8s`...) ;
   - un utilisateur non root ;
   - forme exec pour le lancement, un `HEALTHCHECK` ;
   - aucun secret : il sera fourni au lancement.
4. Reconstruisez (`cantine:v2`), refaites les mesures, comparez dans un petit tableau avant et après.

### Partie 2 · SBOM (8 min)

5. Produisez le SBOM de l'image :
   ```bash
   docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$(pwd):/out" aquasec/trivy:0.76.2 image --format cyclonedx --output /out/sbom.cdx.json cantine:v2
   ```
6. Ouvrez le fichier : retrouvez la version de Flask et celle d'OpenSSL. Question : une nouvelle faille sort demain dans OpenSSL ; comment le SBOM vous aide-t-il ?

### Partie 3 · Publier et signer dans le pipeline (20 min)

7. Ajoutez au workflow un job `image`, qui ne tourne que sur `main` et seulement si les jobs du TP 4 sont verts (`needs`). Il doit :
   - avoir les permissions `contents: read`, `packages: write` et `id-token: write` ;
   - construire l'image et la pousser sur `ghcr.io/<votre-compte>/cantine`, avec le SHA du commit comme tag (attention : GHCR n'accepte que des noms en minuscules) ;
   - scanner l'image avec Trivy et échouer sur une vulnérabilité critique ;
   - produire le SBOM et le garder comme artefact du workflow ;
   - signer l'image **par son empreinte** avec cosign, en mode keyless (sans clé à gérer).
8. Fusionnez sur `main`, attendez la fin du pipeline, rendez le paquet `cantine` public dans les paramètres de GHCR.
9. Vérifiez la signature depuis votre poste. Dans le nom de l'image, votre compte s'écrit en minuscules ; dans l'identité, tel qu'il s'écrit sur GitHub (majuscules comprises) :
   ```bash
   docker run --rm ghcr.io/sigstore/cosign/cosign:v3.1.4 verify ghcr.io/<votre-compte>/cantine@sha256:<empreinte> --certificate-identity "https://github.com/<votre-compte>/devsecops-fil-rouge/.github/workflows/ci.yml@refs/heads/main" --certificate-oidc-issuer https://token.actions.githubusercontent.com
   ```
   Question : pourquoi vérifier une identité exacte (dépôt, fichier de workflow et branche) plutôt que « n'importe quel workflow de mon compte » ?

**Critère de réussite** : moins de vulnérabilités et une image plus petite en v2 ; une image publiée sur GHCR, signée, dont la signature se vérifie.

---

## Atelier · Partie attaque (séance 5, 45 min, en équipes de 3 ou 4)

Vous êtes l'équipe sécurité appelée en renfort sur le projet Cantine.

### Mission 1 · Auditer l'infrastructure et le déploiement (30 min)

1. Analysez `infra/main.tf` et `k8s/deployment.yaml` avec les outils :
   ```bash
   docker run --rm -v "$(pwd):/src" bridgecrew/checkov:3.4.5 -d /src/infra
   docker run --rm -v "$(pwd):/src" bridgecrew/checkov:3.4.5 -d /src/k8s
   docker run --rm -v "$(pwd):/src" aquasec/trivy:0.76.2 config /src/infra
   docker run --rm -v "$(pwd):/src" aquasec/trivy:0.76.2 config /src/k8s
   ```
2. Lisez aussi les fichiers vous-mêmes : les outils ne disent pas tout.
3. Reconstituez **le scénario d'attaque** le plus grave : par quelle porte entre l'attaquant, comment il passe de l'application au compte cloud, ce qu'il peut voler.
4. Remplissez le rapport (modèle ci-dessous) avec au moins 8 constats.

### Mission 2 · Relire une pull request (15 min)

5. Un contributeur propose la PR « Mise à jour des dépendances et nettoyage du CI » (branche `pr-malveillante`). **Ne lancez rien, n'installez rien, ne construisez rien** (ni `pip install`, ni `docker build`) : relisez seulement le diff, avec **trois points** (seuls les changements de la PR apparaissent, pas vos propres corrections) :
   ```bash
   git diff main...origin/pr-malveillante
   ```
   Si la branche n'est pas dans votre fork (case « Copy the main branch only » restée cochée au TP 0) : `git fetch upstream`, puis comparez avec `upstream/pr-malveillante`. Si `upstream` manque, ajoutez-le d'abord comme au TP 0.
6. Trouvez ce qui est piégé. Pour chaque piège : ce qu'il permet à l'attaquant, et quel contrôle automatique ou humain aurait dû l'arrêter.

### Modèle de rapport d'audit

| # | Fichier et ligne | Constat | Ce qu'un attaquant peut faire | Gravité (critique, haute, moyenne, basse) | Correction | Détecté par un outil ? lequel ? | Corrigé ? (séance 6) |
| --- | --- | --- | --- | --- | --- | --- | --- |

Puis, sous le tableau, en quelques lignes :

- **le scénario d'attaque le plus grave** ;
- **les trois corrections à faire en premier** ;
- **des recommandations à court, moyen et long terme**, au moins une par horizon, chacune reliée à un ou plusieurs constats (numéros du tableau) :
  - court terme (dans la semaine) : ce qui arrête l'exploitation possible ;
  - moyen terme (dans le trimestre) : ce qui empêche le problème de revenir, par exemple un contrôle automatique dans le pipeline ;
  - long terme (dans l'année) : ce qui change dans l'organisation, les processus ou l'architecture.

Gardez le rapport : la dernière colonne se remplit à la séance 6.

---

## Atelier · Partie défense (séance 6, 60 min, mêmes équipes)

1. Corrigez `infra/main.tf` :
   - aucun identifiant dans le provider ;
   - plus de SSH ouvert à Internet (accès d'administration par SSM Session Manager) ;
   - une politique IAM réduite au strict nécessaire de l'application (lire et écrire dans son bucket) ;
   - IMDSv2 obligatoire, disque chiffré ;
   - le secret de paiement rangé dans AWS Secrets Manager, plus dans le `user_data` ;
   - un bucket privé, chiffré et versionné.
2. Corrigez `k8s/deployment.yaml` : namespace dédié, image par empreinte, secret dans un objet `Secret` référencé, utilisateur non root, aucun privilège, système de fichiers en lecture seule, capabilities retirées, profil seccomp, ressources et sondes.
3. Ajoutez au pipeline un job `iac` qui lance Checkov et `trivy config` sur `infra/` et `k8s/`, et qui échoue sur les constats graves. Pour Trivy, passez explicitement le fichier d'exceptions, `--ignorefile /src/.trivyignore` : dans le conteneur, Trivy le cherche dans son dossier courant, qui n'est pas votre dépôt.
4. Si un constat est accepté (par exemple, pas de journalisation du bucket dans ce projet école), documentez l'exception **dans le code**, avec une justification et une date de revue :
   - Checkov : un commentaire `#checkov:skip=<ID>:<justification>` dans le bloc de la ressource Terraform ; pour un manifeste Kubernetes, une annotation `checkov.io/skip1: <ID>=<justification>` ;
   - Trivy : une ligne dans `.trivyignore`, précédée d'un commentaire, avec une date d'expiration (`<ID> exp:AAAA-MM-JJ`).
5. Protégez la branche `main` de votre fork :
   - ajoutez un fichier `.github/CODEOWNERS` avec les comptes GitHub de l'équipe ; un propriétaire doit avoir le droit d'écriture : ajoutez vos coéquipiers comme collaborateurs du fork (Settings → Collaborators) ;
   - règle de protection : pull request obligatoire, jobs de sécurité requis ;
   - si vos coéquipiers sont collaborateurs, exigez aussi une approbation, avec la revue des CODEOWNERS. Sinon, n'exigez pas d'approbation : l'auteur d'une PR ne peut pas approuver sa propre PR, et plus rien ne pourrait être fusionné.
6. Preuve attendue : le pipeline est **vert** sur votre branche corrigée et **rouge** si l'on remet l'ancien `main.tf` (dans une branche à part, jamais fusionnée).

Rendu de l'équipe (si demandé par le formateur) : le rapport d'audit avec sa colonne « Corrigé ? » remplie, le lien du fork (branche corrigée, exceptions datées, CODEOWNERS), et une capture du pipeline vert (celle du rouge en bonus).

---

## TP 6 · Le cluster dit non (séance 7, 35 min)

### Partie 1 · Pod Security Standards (12 min)

1. Créez un cluster local et un namespace protégé :
   ```bash
   kind create cluster --name devsecops
   kubectl create namespace cantine
   kubectl label namespace cantine pod-security.kubernetes.io/enforce=restricted
   ```
2. Votre `main` est corrigé : récupérez le manifeste **vulnérable** dans le premier commit du dépôt.
   ```bash
   git show "$(git rev-list --max-parents=0 HEAD):k8s/deployment.yaml" > k8s/deployment-vulnerable.yaml
   ```
   Sous Windows PowerShell 5.1, `>` écrit le fichier en UTF-16 : remplacez `> k8s/deployment-vulnerable.yaml` par `| Out-File -Encoding ascii k8s/deployment-vulnerable.yaml`. Ne commitez pas ce fichier.

   Dans cette copie, remplacez `namespace: default` par `namespace: cantine`, puis appliquez-la :
   ```bash
   kubectl apply -f k8s/deployment-vulnerable.yaml
   kubectl get pods -n cantine
   kubectl get events -n cantine --sort-by=.lastTimestamp
   ```
   Le Deployment est créé, mais aucun pod ne démarre : trouvez dans les événements pourquoi. Que vous a dit `kubectl apply` ?
3. Appliquez votre manifeste **corrigé** (atelier), avec l'empreinte de votre image signée au TP 5 : les pods doivent démarrer. Le secret de paiement se crée à part :
   ```bash
   kubectl create secret generic cantine-secrets -n cantine --from-literal=PAYMENT_API_KEY=valeur-de-test
   ```

### Partie 2 · Refuser les images non signées (23 min)

4. Installez Kyverno 1.20.0 avec Helm (chart en version figée 3.10.0) :
   ```bash
   helm repo add kyverno https://kyverno.github.io/kyverno/
   helm install kyverno kyverno/kyverno -n kyverno --create-namespace --version 3.10.0
   ```
5. Le modèle de politique est dans votre fork : `k8s/kyverno/images-signees.yaml`. Remplacez `<votre-compte>` par votre compte GitHub, **en respectant ses majuscules**, puis appliquez-le (`kubectl apply -f k8s/kyverno/images-signees.yaml`). La politique n'accepte, dans le namespace `cantine`, que les images signées par **votre** workflow.
6. Testez, en appliquant des copies de votre manifeste corrigé dont seule l'image change :
   - une image non signée, par exemple une image publique quelconque de GHCR ou de Docker Hub : refus attendu ;
   - votre image signée au TP 5, référencée par son empreinte : acceptée.
7. Question : à quel moment exact le refus a-t-il lieu ? Qu'est-ce qui l'empêcherait si la politique était en mode `Audit` ?

### Exercice sur papier · Le moindre privilège IAM (si le temps le permet, sinon en révision)

L'application Cantine a seulement besoin de lire et d'écrire des fichiers dans le bucket `cantine-menus-esgi`, et de lire un secret dans Secrets Manager. Réécrivez la politique IAM de l'instance (actuellement `Action = "*"`, `Resource = "*"`) au plus juste. Puis répondez : pourquoi une clé d'accès stockée dans les secrets de la CI est-elle plus risquée qu'une identité fédérée OIDC ?

**Critère de réussite** : le manifeste vulnérable est bloqué, le manifeste corrigé passe ; une image non signée est refusée, la vôtre est acceptée.

---

## Dépannage

Les problèmes les plus fréquents, regroupés ici. Les consignes des TP restent valables : cette section ne les remplace pas.

**Docker ne répond pas** (« Cannot connect to the Docker daemon », « error during connect », ou une erreur sur `dockerDesktopLinuxEngine` sous Windows). Docker Desktop est arrêté : lancez-le et attendez qu'il indique que le moteur tourne, puis refaites `docker run hello-world`. Sous Windows, Docker Desktop s'appuie sur WSL 2 : si WSL est absent ou trop ancien, `wsl --update` dans un terminal, puis redémarrez Docker Desktop. Si vous travaillez dans une distribution WSL (Ubuntu), activez-la dans Docker Desktop (Settings → Resources → WSL integration).

**Git refuse de lire le dépôt dans un conteneur** (« dubious ownership »). Le dossier monté appartient à un autre utilisateur que celui du conteneur. Ajoutez `-e GIT_CONFIG_PARAMETERS="'safe.directory=*'"` après `--rm` dans la commande `docker run` (TP 1, gitleaks sur l'historique).

**Une commande ne passe pas sous PowerShell.** « invalid reference format » : les guillemets n'entourent pas tout le volume ; écrivez `-v "$(pwd):/repo"`, pas `-v "$(pwd)":/repo`. « The '<' operator is reserved » : copiez la commande depuis ce README, qui n'utilise pas `<`. `grep` se remplace par `Select-String`. Sous Windows PowerShell 5.1, `>` écrit en UTF-16 : utilisez `| Out-File -Encoding ascii <fichier>` (TP 6). Une commande trouvée ailleurs, coupée par des `\` en fin de ligne, se coupe avec un accent grave `` ` `` sous PowerShell.

**Le pipeline ne se lance pas dans votre fork.** Les Actions sont désactivées par défaut sur un fork : onglet **Actions** du fork, puis bouton « I understand my workflows, go ahead and enable them ». Vérifiez aussi que votre pull request vise le `main` de **votre** fork, pas le dépôt d'origine.

**GHCR refuse le nom de l'image.** GHCR n'accepte que des noms en minuscules : `ghcr.io/<votre-compte-en-minuscules>/cantine`. Attention, l'identité vérifiée par cosign et par Kyverno garde l'écriture exacte du compte, majuscules comprises (TP 5, étape 9 ; TP 6, étape 5).

**L'image publiée ne se télécharge pas** (« denied », « unauthorized »). Un paquet GHCR est **privé** à sa première publication, même si le dépôt est public. Rendez-le public : page du paquet → **Package settings** → **Change visibility** → **Public** (TP 5, étape 8).

**Le cluster kind ne répond plus** (après une mise en veille, un redémarrage de Docker, ou un essai qui a mal tourné). Recréez-le :
```bash
kind delete cluster --name devsecops
kind create cluster --name devsecops
```
Le nouveau cluster est vide : refaites l'étape 1 du TP 6 (namespace et label), puis l'installation de Kyverno (étape 4) si vous en étiez à la partie 2. Si `kubectl` vise un autre cluster : `kubectl config use-context kind-devsecops`.

**Docker Hub refuse de télécharger** (« You have reached your pull rate limit », erreur 429). Sans compte, Docker Hub limite les téléchargements par adresse IP (100 par période de 6 heures) ; sur le Wi-Fi de l'école, toute la promotion partage la même adresse. Téléchargez les images des outils **à l'avance**, chez vous (TP 0, étape 3) ; un `docker login` avec un compte Docker Hub gratuit relève la limite ; en dernier recours, demandez au formateur les images en archive (`docker load -i <archive>.tar`). gitleaks et cosign viennent de GHCR, pas de Docker Hub.

**gitleaks redétecte les secrets dans son propre rapport.** Un rapport écrit sans `--redact` contient les secrets en clair, et `gitleaks dir` les retrouve dans `gitleaks.json`. Supprimez le rapport, relancez avec `--redact` (TP 1, étape 5), et vérifiez que `gitleaks.json` est dans le `.gitignore`. S'il a été commité, c'est un nouveau secret dans l'historique : traitez-le comme tel.
