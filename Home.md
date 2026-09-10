#  Bienvenue sur le Wiki de StreamVault Automation

Ce dépôt héberge le pipeline d'automatisation et de modélisation sémantique pour **StreamVault**, transformant des données NoSQL (MongoDB) en ontologies normalisées (RDF/OWL).

---

##  Architecture du Projet

Le projet repose sur un écosystème conteneurisé orchestré via Docker Compose, regroupant :
- **MongoDB** : Base de données NoSQL source stockant le catalogue de streaming.
- **Mongo Express** : Interface d'administration web pour visualiser les données en direct.
- **WebVOWL** : Visualiseur interactif pour explorer l'ontologie générée.
- **App (Python)** : Script d'automatisation (`rdflib`, `pymongo`, `logging`) qui extrait les données, exécute des requêtes de transformation et produit l'ontologie OWL.

---

##  Bonnes pratiques et Industrialisation

Le projet applique des standards de développement rigoureux :
- **Traçabilité des conteneurs** : Utilisation du module standard `logging` de Python (remplaçant les instructions `print()`) pour des logs propres, horodatés et exploitables dans Docker.
- **Cycle de vie Git** : Gestion des évolutions via des branches de fonctionnalités (*feature branches*), des Pull Requests documentées et des revues de code avant fusion sur `main`.

---

##  Documentation disponible

- [Guide de démarrage rapide (README)](https://github.com/GregoryElBajoury/automation-streamvault-mongodb#readme)
- [Journal des évolutions (Changelog)](https://github.com/GregoryElBajoury/automation-streamvault-mongodb/pulls)
