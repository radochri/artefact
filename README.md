# 🕵️ CyberWatch

Écran mural à cinq vues en alternance : fuites de données en Belgique, vulnérabilités (CVE) prioritaires,
pannes de services, fins de support et phishing en Belgique. Page statique, sans installation : elle s'ouvre dans un navigateur.

## Mise en ligne

**Settings → Pages → Build and deployment** : source **Deploy from a branch**, branche `main`, dossier `/ (root)`.
La page est servie sur `https://iosys.be/` (fichier `CNAME`, zone DNS chez OVHcloud).

Liens directs : `#fuites`, `#cve`, `#pannes`, `#echeances`, `#phishing`. Le bouton **Alternance** relance le défilement.

## Données

**Actualisations automatiques supprimées le 29/12/2026**, au profit de [CyberAlert](https://github.com/radochri/cyberalert).
Seules les pannes restent interrogées en direct. Le tableau ci-dessous décrit l'ancien fonctionnement.

| Vue | Fichier | Actualisation |
|---|---|---|
| Fuites | `fuites.txt` | Une ligne par incident ; la première ligne, `#maj`, porte la date de la dernière vérification |
| CVE | `cve.json` | GitHub Actions, toutes les 3 heures (`outils/maj_cve.py`) |
| Alertes CERT-FR | `alertes.json` | GitHub Actions, toutes les 3 heures (`outils/maj_alertes.py`) |
| Échéances | `echeances.json` | GitHub Actions, toutes les 3 heures (`outils/maj_echeances.py`, liste `PRODUITS` modifiable) |
| Phishing | `phishing.txt` | Une ligne par campagne : date, nom utilisé, canal, scénario, thème, source, lien ; `#maj` porte la date de vérification |
| Pannes | aucun | Interrogées en direct par le navigateur, toutes les 2 minutes |

La page relit ces fichiers toutes les 10 minutes, sans rechargement. Pour lancer une actualisation à la main :
**Actions → Actualisation CVE et alertes CERT-FR → Run workflow**.

## À savoir

- La page « Appels frauduleux » de la vue Phishing est un texte fixe dans `index.html` (chiffres IBPT du 1er semestre 2026).
- Les tests d'accès de la vue Pannes sont faits depuis le poste qui affiche la page.
- L'historique de 24 heures des pannes est propre à ce navigateur.
- GitHub suspend les actualisations planifiées d'un dépôt public après 60 jours sans activité.
- Sources : FrenchBreaches, NVD (miroir fkie-cad), CISA KEV, FIRST EPSS, CERT-FR, pages d'état des éditeurs, GeoCables, endoflife.date.
