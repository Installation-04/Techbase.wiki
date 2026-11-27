# Recherche et notifications

## La recherche globale

Le champ de recherche de la page **Accueil** cherche en même temps dans trois familles de données (jusqu'à 10 résultats chacune) :

| Famille | Champs cherchés |
|---|---|
| **Clients** | nom, numéro de contrat, responsable |
| **Équipements** | nom, numéro de série, type |
| **Contacts** | nom, courriel, téléphone |

![Recherche globale](https://raw.githubusercontent.com/Installation-04/Techbase/main/docs/images/04-recherche-globale.png)

Cliquez sur un résultat pour ouvrir la fiche du client concerné. La recherche ignore la casse, mais **pas les accents** : « chaudiere » ne trouve pas « Chaudière ».

Dans la liste **Clients**, un second champ filtre les clients par nom, contrat ou responsable.

## Les notifications dans l'application

La cloche 🔔, en haut à droite, affiche le **nombre de notifications non lues** et, au clic, la liste.

![Notifications](https://raw.githubusercontent.com/Installation-04/Techbase/main/docs/images/21-notifications.png)

- Un technicien est notifié dès qu'un **bon de service lui est assigné** : « Vous avez été assigné au bon de service « … » (client) ».
- Les **administrateurs** reçoivent aussi, chaque jour, un rappel par type d'alerte : « Maintenances en retard : N », « Maintenances à venir (30 j) : N », « EPI expirés : N », « EPI bientôt expirés (30 j) : N » (voir [Maintenance et rappels](Maintenance-et-rappels#les-rappels)).
- **Tout marquer comme lu** vide le compteur.
- Le compteur se rafraîchit toutes les 60 secondes.

## Les courriels (facultatif)

Si la variable `RESEND_API_KEY` est définie dans le `.env` (voir [Administration](Administration)), TechIBase envoie aussi :

- un **courriel d'assignation** au technicien, en plus de la notification ;
- un **résumé quotidien aux administrateurs** : maintenance en retard et à venir, EPI en stock faible (2 ou moins), EPI expirés et bientôt expirés (rien n'est envoyé s'il n'y a rien à signaler).

Sans cette variable, tout fonctionne ; il n'y a simplement pas de courriel.
