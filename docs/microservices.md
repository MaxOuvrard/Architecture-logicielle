# Architecture microservices.
## By Dylan, Ethan, Maxence 
 
## Identifier les microservices.
- Service Utilisateur
    - Gestion des utilisateurs et de leurs abonnements
    - Gestion des profils
    - Gestion des rôles
    - Gestion de connexion
    - Gestion de création
    - Gestion de la localisation
    - Gestion des favories
- Catalogue
    - Catalogue de contenus (films, séries, documentaires)
    - Gestion des langues / sous titres
    - Gestion des thèmes
    - Téléchargement
    - Gestion des métadonnées : titres, descriptions, genres, affiches.
    - Gestion des indexations et recherche dans le catalogue
- Recommandation
    - Recommandations personnalisées en fonction des habitudes de visionnage
- Paiement
    - Facturation et paiement (gestion des abonnements, moyens de paiement)
    - Gestion des types de paiement
    - Gestion des remboursements
- Lecture Vidéo
    - Lecture vidéo (streaming adaptatif)
 
## Définir les entités
 
- Utilisateur (id, email, nom, mdp, date de création,
- Profil (id,nom, type de profil, avatar, mdp, langue, préférences)
- Rôle (id, type de rôle)
- Localisation (id, pays, region_id)
- Abonnement (id, type d’abonnement, date de début, status)
- Film ( id, titre, description, duree, genre_id, date_sortie, pegi)
- Série (id, titre, description)
- Saison (id, numero_saison, serie_id)
- Épisode (id, titre, numero_episode, saison_id, duree)
- Thème (id, nom) exemple : Drame …
- Facture (id, user_id, …)
- Historique de visionnage (id, thème film)
- Recommandation (id, user_id, historique de visionnage)
- Catalogue
- Thème (id, name)
- Tickets (id, conversation, titre, user)
- Message (id, user)
- Notifications
- Sous-Titre
- Langue
 
## Cartographier les interactions
 
Lien carte : https://drive.google.com/file/d/1OapQgu268qlfFA2Z_-XI3FzyEFaILDwq/view?usp=drive_link
 
## Anticiper les défis techniques
 
### Cohérence des données (transactions distribuées)
 
Chaque microservice a sa propre base de données → impossible d’utiliser une transaction globale (ex : créer un utilisateur + facturer dans la même transaction).
 
### Sécurité et authentification entre services
 
Les microservices doivent se faire confiance sans exposer d’accès non autorisés.
L’authentification utilisateur et la sécurisation des communications inter-services sont critiques.
 
### Monitoring, observabilité et logs centralisés
 
Avec 10+ services, il devient difficile de comprendre ce qui se passe quand quelque chose tombe en panne.
    
### Gestion des pannes et de la latence
 
Chaque appel réseau est un point de défaillance potentiel.
Une lenteur d’un service peut bloquer toute la chaîne (effet domino).   

## Diagramme

![Diagramme entitée](/img/Diagramme_entitee.png)

Diagramme d'entitées

![Diagramme service](/img/Diagramme_service.png)
Diagramme services

https://app.diagrams.net/#G1OapQgu268qlfFA2Z_-XI3FzyEFaILDwq#%7B%22pageId%22%3A%22h2NNae5hj90rSbpnHhOx%22%7D