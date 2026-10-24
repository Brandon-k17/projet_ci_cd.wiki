# DrivePARC

DrivePARC est une application de gestion de parc automobile développée pour l'IUC. Elle permet de suivre les véhicules, les conducteurs, les entretiens, la consommation de carburant, les rapports et les notifications, selon le rôle de chaque utilisateur.

## Composants

- **Backend** : API REST Django et Django REST Framework, authentification JWT (SimpleJWT).
- **Frontend** : application React avec Vite.
- **Base de données** : SQLite par défaut pour le développement local.

## À qui s'adresse cette documentation

**Utilisateurs de l'application**

- Administrateurs et gestionnaires du parc
- Personnel de l'IUC qui réserve et utilise des véhicules
- Conducteurs
- Techniciens de maintenance

Le détail des droits de chaque rôle est dans [Rôles et permissions](Roles-et-permissions).

**Développeurs et techniciens de maintenance**

Si vous installez, faites évoluer ou maintenez l'application, commencez par [Installation](Installation) puis [Architecture](Architecture).

## Par où commencer

- Premiers pas dans l'application : [Prise en main](Prise-en-main)
- Installation et démarrage local : [Installation](Installation)
- Organisation technique : [Architecture](Architecture)
- Questions fréquentes et dépannage : [FAQ](FAQ) et [Dépannage](Depannage)
