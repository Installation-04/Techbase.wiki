# Wiki TechIBase

**TechIBase** centralise tout ce dont un technicien de terrain a besoin avant, pendant et après une intervention : fiches clients, équipements, procédures, mots de passe, contacts, EPI, journal, documents et bons de service.

![Tableau de bord de TechIBase](https://raw.githubusercontent.com/Installation-04/Techbase/main/docs/images/03-accueil.png)

> Toutes les captures de ce wiki montrent des **données fictives** (entreprises, personnes, numéros `555-01xx` et mots de passe inventés).

## Par où commencer

| Je veux… | Page |
|---|---|
| installer TechIBase sur mon serveur | [Installation](Installation) |
| me connecter, créer le premier compte, me repérer | [Premiers pas](Premiers-pas) |
| consulter ou remplir la fiche d'un client | [La fiche client](Fiche-client) |
| planifier et suivre des interventions | [Bons de service](Bons-de-service) |
| retrouver une information vite, être alerté | [Recherche et notifications](Recherche-et-notifications) |
| gérer les comptes, le SSO, les courriels | [Administration](Administration) |
| mettre à jour, choisir une version, revenir en arrière | [Versions et mises à jour](Versions-et-mises-a-jour) |
| comprendre un message d'erreur | [Dépannage](Depannage) |

## En bref

- **Application web** (React) servie par nginx, **API** Node.js/Express, base **PostgreSQL**. Tout tourne dans des conteneurs Docker : base de données, API, planificateur des tâches quotidiennes et application web.
- **Utilisable sur téléphone** : la barre latérale devient un menu, les pages s'adaptent à l'écran.
- **Les mots de passe des clients sont chiffrés** dans la base et masqués à l'écran tant que vous ne cliquez pas sur « Afficher ».
- **Un seul fichier de configuration** : `.env`. Les données vivent dans deux volumes Docker (`db_data` et `uploads`) qu'il faut sauvegarder.
- Le projet est en **bêta** (versions `0.0.x`) : voir [Versions et mises à jour](Versions-et-mises-a-jour).

## Pour les développeurs

Le [README du dépôt](https://github.com/Installation-04/Techbase/blob/main/README.md) décrit l'architecture, les variables d'environnement, les tests et le développement local sans Docker. Le [CHANGELOG](https://github.com/Installation-04/Techbase/blob/main/CHANGELOG.md) liste ce qui change à chaque version.
