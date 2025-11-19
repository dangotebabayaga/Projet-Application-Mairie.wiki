Architecture : MVC (Modèle-Vue-Contrôleur)
# Normes techniques
## Technologies utilisées
* Back-end: Symfony (PHP Framework)
* Front-end: Angular (TypeScript Framework)
* Base de données : POSTGRESQL
* Conteneurisation : Docker
* Contrôle de version : Git (hébergement GitHub)
## Normes de codage
**Côté Symfony (PHP)**
* Respect du PHP Standards Recommandations) :
 * Nommage des classes en PascalCase
 * Nommage des variables et méthodes en camelCase
 * Utilisation des namespaces cohérents
 * Indentation de 4 espaces
 * Fichiers encodés en UTF-8 sans BOM
* Documentation des classes et fonctions à l’aide de docblocks PHPDoc
* Organisation du code suivant l’architecture MVC :
 * src/Controller : logique de contrôle
 * src/Entity : entités de la base de données
 * templates/ : vues Twig

**Côté Angular (TypeScript)**
* Respect du Angular Style Guide (Google) :
 * Nom des fichiers en kebab-case
 * Nom des classes en PascalCase
 * Nom des variables et fonctions en camelCase
 * Indentation de 2 espaces
* Documentation via JSDoc / TypeDoc
* Séparation des responsabilités :
 * components/ : affichage et interactions
 * services/ : logique métier et appels API
 * models/ : interfaces et types de données
* Tests unitaires

# Normes de conteneurisation (Docker)

* Chaque service doit avoir son propre conteneur :
 * php-fpm (Symfony)
 * nginx (serveur web)
 * mysql ou postgres
 * angular (front-end)
* Définition centralisée via un docker-compose.yml
* Nommage cohérent des conteneurs, images et volumes
* Variables d’environnement stockées dans un fichier .env
# Normes de sécurité
Hashage des mots de passe
Accès sécurisé par rôles (citoyen / élu)
Utilisation du protocole HTTPS
Respect du RGPD (données personnelles des citoyens)
 
4. Normes d’ergonomie et accessibilité
Interface responsive et claire
Textes lisibles et contrastés
Navigation intuitive et adaptée aux deux profils :
Citoyen : simplicité, rapidité d’accès aux démarches
Élu : accès à la gestion, statistiques, suivi des demandes
 
5. Normes de documentation
Documentation du code :
PHPDoc pour Symfony
JSDoc pour Angular
Documentation technique :
Schéma d’architecture
Schéma de base de données
Manuel d’installation (Docker)
Dossier de conception à jour
Gestion des versions et journalisation via Git
6. Normes de gestion de projet
Méthodologie Agile/Scrum
Sprint, backlog, user stories
Suivi via un tableau de tâches (Gantt)
Tests unitaires et d’intégration automatisés
Déploiement continu (CI/CD) optionnel via GitHub Actions ou GitLab CI
7. Norme de qualité code et commentaire
 	7.1 Qualité du code
Le code doit être :
Lisible, structuré, et modulaire
Facilement maintenable et testable
Noms explicites pour variables, fonctions et classes
Réduction de la redondance
Code organisé par responsabilités :
Contrôleurs : logique d’interface
Services : logique métier
Repositories : accès aux données
Revue de code systématique avant toute fusion (Merge Request / Pull Request)
7.2 Commentaires et documentation interne
Les commentaires doivent :
Décrire les algorithmes complexes ou les cas particuliers
Expliquer le comment
Indentation uniforme :
2 espaces pour Angular
4 espaces pour Symfony
Tous les fichiers importants doivent être décrits (Auteur, date, rôle du fichier)
Utilisation d’un linter permettant de corriger le code :
eslint pour Angular
phpcs pour Symfony
Suppression des commentaires obsolètes avant chaque livraison
