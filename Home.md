![TechIBase — Tout le dossier client, avant, pendant et après l'intervention](https://raw.githubusercontent.com/Installation-04/Techbase/main/docs/images/techibase-banner.png)

# Wiki TechIBase

**TechIBase** centralise tout ce dont un technicien de terrain a besoin avant, pendant et après une intervention : fiches clients, équipements, procédures, mots de passe, contacts, EPI, journal, documents et bons de service. Il est **open source**, **auto-hébergeable** et s'installe avec Docker en une commande.

> **État : bêta (versions `0.0.x`).** Fiches clients, bons de service, maintenance préventive avec cycles et rappels, vue mobile « Ma journée », rapports d'intervention signés (PDF), coffre-fort de mots de passe chiffré, journal d'audit, administration (mises à jour en un clic facultatives), connexion SSO facultative, mode clair et sombre. À essayer avec des données fictives avant de lui confier des données sensibles : voir [Versions et mises à jour](Versions-et-mises-a-jour).

![Tableau de bord de TechIBase](https://raw.githubusercontent.com/Installation-04/Techbase/main/docs/images/03-accueil.png)

> Toutes les captures de ce wiki montrent des **données fictives** (entreprises, personnes, numéros `555-01xx` et mots de passe inventés).

## Par où commencer

| Je veux… | Page |
|---|---|
| installer TechIBase sur mon serveur | [Installation](Installation) |
| me connecter, créer le premier compte, me repérer | [Premiers pas](Premiers-pas) |
| consulter ou remplir la fiche d'un client | [La fiche client](Fiche-client) |
| planifier et suivre des interventions | [Bons de service](Bons-de-service) |
| voir mes interventions du jour depuis mon téléphone | [Ma journée](Ma-journee) |
| continuer à travailler sans réseau | [Mode hors ligne](Mode-hors-ligne) |
| faire signer un rapport au client et produire un PDF | [Rapports d'intervention](Rapports-d-intervention) |
| ne plus oublier une maintenance ni un EPI expiré | [Maintenance et rappels](Maintenance-et-rappels) |
| retrouver une information vite, être alerté | [Recherche et notifications](Recherche-et-notifications) |
| gérer les comptes, le SSO, les courriels | [Administration](Administration) |
| savoir qui a fait quoi | [Journal d'audit](Journal-d-audit) |
| mettre à jour, choisir une version, revenir en arrière | [Versions et mises à jour](Versions-et-mises-a-jour) |
| comprendre un message d'erreur | [Dépannage](Depannage) |

## Pour installer et exploiter
- [Installation](Installation) — une commande, un seul conteneur, port `26591`, HTTPS, sauvegarde et restauration
- [Administration](Administration) — version et mises à jour, santé du serveur, comptes, SSO, courriels, planificateur
- [Journal d'audit](Journal-d-audit) — connexions, actions sensibles, accès au coffre-fort, export CSV, conservation
- [Versions et mises à jour](Versions-et-mises-a-jour) — numéros de version, images Docker, mise à jour et retour arrière
- [Versions et releases](Versions-et-releases) — numéros de version, tags, publier une version (mainteneurs)
- [Dépannage](Depannage) — l'installation, l'application, la vérification de bout en bout
- [FAQ](FAQ) — port, emplacement des données, sauvegarde, mise à jour, mot de passe administrateur oublié

## Pour utiliser l'application
- [Premiers pas](Premiers-pas) — connexion, premier compte (administrateur), barre latérale, tableau de bord
- [La fiche client](Fiche-client) — équipements, bons de service, procédures, mots de passe, contacts, EPI, journal, documents
- [Bons de service](Bons-de-service) — le tableau, l'assignation, les bons préventifs automatiques
- [Ma journée](Ma-journee) — la vue téléphone du technicien : démarrer, terminer, appeler, ouvrir la carte, noter
- [Rapports d'intervention](Rapports-d-intervention) — travaux, pièces, temps, signature du client, PDF
- [Maintenance et rappels](Maintenance-et-rappels) — cycles, report automatique, alertes de l'accueil, EPI expirés
- [Recherche et notifications](Recherche-et-notifications) — recherche globale, cloche, courriels
- [Mode hors ligne](Mode-hors-ligne) — travailler sans réseau : changements mis en file d'attente puis envoyés tout seuls
- [Mode sombre](Mode-sombre) — thème clair, sombre ou automatique

## Pour comprendre le projet
- [README du dépôt](https://github.com/Installation-04/Techbase/blob/main/README.md) — architecture, variables d'environnement, tests, développement local sans Docker
- [Journal des versions](https://github.com/Installation-04/Techbase/blob/main/CHANGELOG.md) — ce qui change à chaque version

## En bref

- **Application web** (React) servie par nginx, **API** Node.js/Express, base **PostgreSQL**. Une nouvelle installation tient dans **un seul conteneur** Docker (application, API, planificateur et base de données) et un seul volume de données.
- **Utilisable sur téléphone** : une barre de navigation en bas de l’écran remplace la barre latérale, les pages s'adaptent à l'écran, et la page [Ma journée](Ma-journee) est pensée pour le terrain.
- **Les mots de passe des clients sont chiffrés** dans la base et masqués à l'écran tant que vous ne cliquez pas sur « Afficher » ; chaque accès est inscrit au [journal d'audit](Journal-d-audit).
- **Un seul fichier de configuration** : `.env`. Les données vivent dans le volume Docker de l'installation, à sauvegarder (voir la [FAQ](FAQ)).

## Avertissement

TechIBase est en bêta : n'y mettez pas de données dont la perte serait grave sans avoir testé votre [sauvegarde](Installation#sauvegarde-et-restauration). Ne l'exposez pas sur Internet sans restreindre l'accès (voir [Administration](Administration#lauto-inscription)).
