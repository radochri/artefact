# Tableau de bord Christophe Radoux

Écran mural à quatre vues en alternance : fuites de données en Belgique, vulnérabilités (CVE) prioritaires,
pannes de services et fins de support. Page statique, sans installation : elle s'ouvre dans un navigateur.

## Mise en ligne

**Settings → Pages → Build and deployment** : source **Deploy from a branch**, branche `main`, dossier `/ (root)`.
La page est ensuite servie sur `https://radochri.github.io/artefact/`.

Liens directs : `#fuites`, `#cve`, `#pannes`, `#echeances`. Le bouton **Alternance** relance le défilement.

## Données

| Vue | Fichier | Actualisation |
|---|---|---|
| Fuites | `fuites.txt` | Une ligne par incident ; la première ligne, `#maj`, porte la date de la dernière vérification |
| CVE | `cve.json` | GitHub Actions, toutes les 3 heures (`outils/maj_cve.py`) |
| Alertes CERT-FR | `alertes.json` | GitHub Actions, toutes les 3 heures (`outils/maj_alertes.py`) |
| Échéances | `echeances.json` | GitHub Actions, toutes les 3 heures (`outils/maj_echeances.py`, liste `PRODUITS` modifiable) |
| Pannes | aucun | Interrogées en direct par le navigateur, toutes les 2 minutes |

La page relit ces fichiers toutes les 10 minutes, sans rechargement. Pour lancer une actualisation à la main :
**Actions → Actualisation CVE et alertes CERT-FR → Run workflow**.

## À savoir

- Les tests d'accès de la vue Pannes sont faits depuis le poste qui affiche la page.
- L'historique de 24 heures des pannes est propre à ce navigateur.
- GitHub suspend les actualisations planifiées d'un dépôt public après 60 jours sans activité.
- Sources : FrenchBreaches, NVD (miroir fkie-cad), CISA KEV, FIRST EPSS, CERT-FR, pages d'état des éditeurs, GeoCables, endoflife.date.
