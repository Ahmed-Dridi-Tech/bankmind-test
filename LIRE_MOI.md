# BankMind : pousser le code sur GitHub à trois

Chacun reçoit un zip et pousse **seulement son contenu**. Les chemins ne se recouvrent pas :
une fois les trois fusionnés, le projet est complet.

| Zip | Contenu |
| --- | --- |
| `dev1_donnees_socle.zip` | configuration commune, `app/core`, `app/ingestion`, documents (`data/raw`), scripts d'ingestion et leurs tests |
| `dev2_moteur_api.zip` | `app/services`, `app/api`, `app/schemas`, `app/models`, évaluation, golden set et leurs tests |
| `dev3_interface_deploiement.zip` | `frontend/`, `docs/`, Docker, Kubernetes, CI |

**Respecter l'ordre : dev1, puis dev2, puis dev3.** Le projet ne fonctionne qu'après les trois.
Chacun utilise son propre compte Git (`git config user.name` et `user.email`).

## Dev 1 (en premier)

1. Créer sur GitHub un dépôt **vide** nommé `bankmind` (sans README), puis ajouter dev2 et dev3
   dans *Settings → Collaborators*.
2. Décompresser le zip dans un nouveau dossier `bankmind`, puis dans ce dossier :

```powershell
git init -b main
git add .
git commit -m "feat: socle du projet et ingestion des données"
git remote add origin https://github.com/<compte>/bankmind.git
git push -u origin main
```

## Dev 2 (après dev1)

```powershell
git clone https://github.com/<compte>/bankmind.git
cd bankmind
git switch -c feat/moteur-api
Expand-Archive <chemin>\dev2_moteur_api.zip -DestinationPath .
git add .
git commit -m "feat: moteur de recherche, API et évaluation"
git push -u origin feat/moteur-api
```

Puis ouvrir une Pull Request sur GitHub, la faire relire et la fusionner.

## Dev 3 (après la fusion de la Pull Request de dev2)

```powershell
git clone https://github.com/<compte>/bankmind.git
cd bankmind
git switch -c feat/interface-deploiement
Expand-Archive <chemin>\dev3_interface_deploiement.zip -DestinationPath .
git add .
git commit -m "feat: interface web, déploiement et documentation"
git push -u origin feat/interface-deploiement
```

Puis Pull Request. La CI GitHub arrive avec ce zip et n'a **jamais été exécutée** : vérifier son
résultat avant de fusionner.

## Après les trois fusions

Les fichiers de réglages locaux ne sont pas dans les zips. Chacun les recrée :

```powershell
git switch main ; git pull
copy .env.example .env
# dans .env : DATABASE_URL=sqlite+aiosqlite:///./bankmind.db
copy frontend\.env.local.example frontend\.env.local
# dans frontend\.env.local, ajouter : NEXT_PUBLIC_DEFAULT_MODE=hybrid
```

Sans la dernière ligne, l'interface utilise le reranker (environ 43 s par recherche sans GPU).
Ensuite, suivre la section « Lancer le projet » de `docs/GUIDE_EQUIPE.md`.
