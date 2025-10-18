# Dossier d’Architecture Technique – Streamlify

**Auteurs :** Kylian Patry, Maxence Ouvrard, Charlotte Spillebout

---

## Table des matières

1. [Analyse des besoins de Streamlify](#analyse-des-besoins-de-streamlify)
2. [Couches d’architecture du projet](#couches-darchitecture-du-projet)

   * [a. Couche fonctionnelle](#a-couche-fonctionnelle)
   * [b. Couche applicative et middleware](#b-couche-applicative-et-middleware)
   * [c. Couche infrastructure](#c-couche-infrastructure)
   * [d. Couche opérationnelle](#d-couche-opérationnelle)
3. [Stack technique et stratégie d’hébergement](#stack-technique-et-stratégie-dhébergement)
4. [Engagements de service](#engagements-de-service)

---

## Analyse des besoins de Streamlify

### Reformulation du besoin

Streamlify est une application de **streaming en ligne** inspirée de Netflix, permettant de parcourir un catalogue, visionner des films et séries, créer un compte, s’abonner et accéder au support client.
Elle doit pouvoir gérer **jusqu’à 10 millions d’utilisateurs simultanés**.

### Cas d’usage principaux

* Visionner des films/séries et reprendre là où on s’est arrêté
* Parcourir les recommandations
* Naviguer dans le catalogue
* S’abonner à un plan
* Accéder au support client
* Gérer plusieurs profils par compte
* Compatible TV, smartphone, tablette, ordinateur

---

### Identification des flux de données

#### Exemples de flux :

* **Consultation du catalogue** : Client → API Catalogue (HTTP)
* **Authentification** : Client → Auth Service → Token JWT
* **Paiement** : Client → Backend Paiement → Fournisseur (Stripe)
* **Streaming vidéo** : Client → CDN → Origin Storage
![](img/Pipeline_video.png)
* **Support client** : Client → Support API / Chat
* **Ingestion catalogue (admin)** : Back-office → Ingestion → Transcodage → Stockage
* **Événements utilisateurs** : Frontend → Event Collector → Kafka → Consumers
* **Recommandations** : Data pipeline ML → Reco Service
* **DRM** : Playback → License Service → DRM Provider
* **Observabilité** : Prometheus / OpenTelemetry / ELK

![](img/Flux_interne_externe.png)

---

### Contraintes non fonctionnelles

* **Disponibilité** : ≥ 99 %
* **Scalabilité** : croissance de 1M à 10M utilisateurs
* **Performance** : réponses < 200 ms
* **Streaming** : adaptatif, mondial via CDN
* **Monitoring** : supervision temps réel et alertes

---

## Couches d’architecture du projet

### a. Couche fonctionnelle

![](img/UseCase.png)

#### Utilisateurs

* Clients finaux, enfants (profils), administrateurs, analystes, techniciens
* Authentification : **OAuth 2.0 / JWT**
* RGPD respecté (consentement, anonymisation)

#### Données manipulées

| Type                     | Format         | Cycle de vie           | Sensibilité   | Qualité    | Référentiel       | Consommateur |
| ------------------------ | -------------- | ---------------------- | ------------- | ---------- | ----------------- | ------------ |
| Contenus vidéos          | Fichiers       | Création → Diffusion   | Très sensible | Très haute | Catalogue/CDN     | Clients      |
| Métadonnées              | JSON / SQL     | Création → MAJ         | Peu sensible  | Haute      | Base catalogue    | Front, Reco  |
| Profils utilisateurs     | JSON / NoSQL   | Création → Suppression | Sensible      | Haute      | Réf. utilisateurs | Backend      |
| Historique de visionnage | Logs / JSON    | Collecte continue      | Sensible      | Haute      | Base analytique   | Reco         |
| Recommandations          | Données ML     | Génération continue    | Interne       | Moyenne    | Pipeline ML       | App client   |
| Logs techniques          | Semi-structuré | Collecte continue      | Peu sensible  | Moyenne    | Monitoring        | Techs        |

#### Principaux traitements

| Bloc             | Type           | Performance     |
| ---------------- | -------------- | --------------- |
| Authentification | Transactionnel | < 1 s           |
| Gestion profil   | Transactionnel | Haute dispo     |
| Streaming vidéo  | Temps réel     | Démarrage < 1 s |
| Recommandation   | Analytique     | Affichage < 1 s |
| Facturation      | Transactionnel | Latence < 2 s   |

---

### Interfaces et flux

| Interface              | Sens    | Format       | Objectif               | Risque         |
| ---------------------- | ------- | ------------ | ---------------------- | -------------- |
| Client ↔ Backend       | Bi      | HTTPS/JSON   | Auth, affichage, vidéo | Latence        |
| Backend ↔ CDN          | Sortant | HTTP         | Diffusion vidéo        | Cache          |
| Backend ↔ Paiement     | Bi      | API REST     | Paiement               | Sécurité       |
| Backend ↔ IA           | Bi      | Kafka / JSON | Recommandations        | Volume         |
| Backend ↔ Fournisseurs | Bi      | API / SFTP   | Contenu                | Formats divers |

---

### Réseau et protocoles

| Type de flux  | Protocole          | Port       | Sens              |
| ------------- | ------------------ | ---------- | ----------------- |
| Streaming     | TCP/UDP (HLS/DASH) | 80/443     | Client → CDN      |
| API           | HTTPS              | 443        | Client → Backend  |
| Microservices | gRPC / HTTP2       | dynamiques | Intra-cloud       |
| Paiement      | HTTPS              | 443        | Backend → externe |
| Admin         | SSH / HTTPS        | 22 / 443   | Admin → système   |

---

### Volumétrie

| Flux            | Unitaire    | Global        | Fréquence  |
| --------------- | ----------- | ------------- | ---------- |
| Vidéo           | 2–10 Go     | Pétaoctets    | Continu    |
| API             | <1 Mo       | Millions/jour | Permanent  |
| Logs            | Quelques Ko | To/jour       | Continu    |
| Recommandations | Go          | To/mois       | Temps réel |
| Paiements       | Ko          | Faible        | Mensuel    |

---

### Performances

* **Temps restitution vidéo :** < 1 s
* **Temps API :** < 300 ms
* **Accès reco :** < 1 s
* **Débit :** 5–25 Mb/s par utilisateur

---

### Zones réseau

| Flux                   | Zones traversées         | Sécurité             |
| ---------------------- | ------------------------ | -------------------- |
| Client → CDN → Backend | Internet → DMZ → Interne | DMZ / Bastion / VLAN |
| Backend ↔ DB           | Interne                  | Zone sécurisée       |
| Backend ↔ Partenaires  | Internet → VPN           | Firewall L4          |
| Admin                  | Interne → Bastion        | VPN interne          |

![Schéma_réseau](img/Schéma_réseau.png)
---

### Gestion du gisement de données

#### Données conservées

* Vidéos, métadonnées, historiques, logs, données IA

#### Données filtrées

* Caches, sessions temporaires, logs inutiles

#### Stockage

| Type            | Format          | Technologie           |
| --------------- | --------------- | --------------------- |
| Vidéos          | Binaire         | S3 / GCS              |
| Métadonnées     | JSON / SQL      | PostgreSQL            |
| Logs            | JSON / Parquet  | DynamoDB / Data Lake  |
| Recommandations | Binaires / JSON | Redis / ElasticSearch |
| Facturation     | Structuré       | SQL                   |

#### Conservation

| Type        | Durée       | Politique                  |
| ----------- | ----------- | -------------------------- |
| Vidéos      | Contrat     | Suppression fin de licence |
| Historique  | 12–24 mois  | Anonymisation              |
| Logs        | 30–90 jours | Purge                      |
| Facturation | 5–10 ans    | Archivage légal            |
| Modèles ML  | Variable    | Mise à jour périodique     |

#### Accès aux données

* **Contrôlé par rôle**
* Clients : lecture seule
* Admins : complet
* Scientifiques : anonymisé
* Techniciens : logs via bastion

---

## b. Couche applicative et middleware

### Middleware et composants

| Composant        | Technologie           | Rôle                        |
| ---------------- | --------------------- | --------------------------- |
| Orchestration    | Kafka / gRPC          | Communication interservices |
| Bases            | PostgreSQL / MongoDB  | Stockage                    |
| Serveur app      | Node.js / Spring Boot | Hébergement microservices   |
| Serveur web      | Nginx                 | Distribution                |
| Sécurité         | WAF / VPN             | Protection réseau           |
| Authentification | OAuth2 / OpenID       | Gestion identités           |

### Critères de choix

* Populaires et maintenues (Kafka, PostgreSQL…)
* Rolling updates (Kubernetes)
* Sécurité via TLS, WAF, IAM
* Open source → coûts réduits

---

## c. Couche Infrastructure

### c.1 Environnement d’hébergement

* **Cloud public AWS**
* **Orchestration :** Kubernetes (EKS)
* **CI/CD :** GitHub Actions + ArgoCD
* **Stockage :** S3
* **Bases :** RDS + Mongo Atlas
* **Broker :** Kafka (MSK)

### c.2 Schéma d’infrastructure (simplifié)

```
Users --> HTTPS --> CDN --> Gateway
AdminUser --> HTTPS --> Admin

Cloud:
  Kubernetes Cluster:
    - Gateway
    - Auth
    - Catalogue
    - Streaming
    - Payment
    - Recommendation
    - Support
    - Admin
    - EventCollector
  Databases:
    - PostgreSQL (RDS)
    - MongoDB (Atlas)
    - Redis (Cache)
    - Kafka (Bus)
    - S3 (Storage)
    - CDN (Edge Nodes)
```

### c.3 Dimensionnement initial

| Composant                  | Taille       | Mode          |
| -------------------------- | ------------ | ------------- |
| API Gateway                | 3 replicas   | autoscaling   |
| Auth / Catalogue / Payment | 3–5 replicas | autoscaling   |
| Streaming                  | 10+ replicas | haute charge  |
| Kafka                      | 3 brokers    | haute dispo   |
| PostgreSQL                 | Multi-AZ     | 2 vCPU / 8 GB |
| Redis                      | Cluster mode | 3 shards      |

### c.4 Sauvegarde et reprise

* **DB** : sauvegarde quotidienne
* **S3** : snapshot hebdo
* **PRA** : redéploiement région secondaire

---

## d. Couche opérationnelle

### d.1 Monitoring (Supervision)

**Objectif :** garantir la disponibilité et la performance.

**Surveillance :**

* Infra : CPU, RAM, réseau, stockage
* Apps : disponibilité API, erreurs, latence
* DB : requêtes lentes, réplication
* Flux vidéo : débit, qualité, erreurs

**Outils :**

* **Prometheus / Grafana** : métriques et alertes
* **ELK Stack / OpenSearch** : logs
* **Alertmanager / PagerDuty** : alertes

![](img/Monitoring.png)

### d.2 Métrologie

| Type         | Exemples              | Fréquence          | Rétention  |
| ------------ | --------------------- | ------------------ | ---------- |
| Techniques   | CPU, RAM, latence     | 10–30 s            | 30–90 j    |
| Applicatives | API, flux vidéo       | 30–60 s            | 6–12 mois  |
| Métier       | abonnements, sessions | horaire/journalier | 12–24 mois |

![Architecture_couche](img/Architecture_couche.png)

---

## Stack technique et stratégie d’hébergement

| Couche         | Technologies         | Rôle                       |
| -------------- | -------------------- | -------------------------- |
| Front-end      | React / Next.js      | Interface utilisateur      |
| Back-end       | Node.js / .NET 9     | API, logique métier        |
| DB             | PostgreSQL + MongoDB | Stockage structuré / NoSQL |
| Message        | Kafka                | Communication interne      |
| Cache          | Redis                | Caching                    |
| Stockage vidéo | S3                   | Contenu multimédia         |
| Orchestration  | Kubernetes           | Scalabilité                |
| Monitoring     | Prometheus / ELK     | Supervision                |
| Auth           | OAuth2 / OpenID      | Sécurité                   |
| CDN            | CloudFront / Akamai  | Diffusion mondiale         |

---

### Justification des choix techniques

* **Performance** : React + Node.js, cache Redis, CDN global
* **Scalabilité** : Kubernetes, Kafka, sharding DB
* **Résilience** : multi-AZ, load balancer, retry/fallback
* **Sécurité** : OAuth2, TLS, WAF, réseau isolé
* **Coût maîtrisé** : open source + paiement à l’usage

---

### Stratégie d’hébergement

* **Cloud AWS multi-AZ**
* **EKS / RDS / S3 / CloudFront / VPC segmenté**
* **Flux vidéo via CDN, analytics via cluster ML**
* **Monitoring centralisé Grafana/ELK**

| Exigence    | Mécanismes                   |
| ----------- | ---------------------------- |
| Scalabilité | Auto-scaling, Redis, CDN     |
| Résilience  | Multi-AZ, retry, LB          |
| Sécurité    | OAuth2, WAF, TLS             |
| Performance | Caching, streaming adaptatif |
| Coût        | Cloud managé, open source    |

---

### SLA / SLO visés

| Indicateur      | Objectif |
| --------------- | -------- |
| Disponibilité   | ≥ 99 %   |
| API             | < 200 ms |
| Démarrage vidéo | < 2 s    |
| Erreurs         | < 0,5 %  |
| MTTR            | < 1 h    |

---

### Sauvegarde et reprise

* **DB :** sauvegarde quotidienne
* **S3 :** snapshots hebdomadaires
* **PRA :** redéploiement en région secondaire
* **PCA :** redondance microservices + CDN

---

### Pipelines CI/CD

**CI :**

* GitHub Actions / GitLab CI
* Tests automatiques à chaque commit

**CD :**

* Déploiement Kubernetes via ArgoCD
* Rolling updates sans interruption

![](img/Pipeline_CI_CD.png)

---

### Surveillance et alerting

* **Prometheus** : métriques systèmes
* **Grafana** : tableaux de bord temps réel
* **ELK** : logs applicatifs
* **PagerDuty** : alertes automatiques

---

## 3. Stack technique et stratégie d’hébergement

![](img/Kuernetes.png)

### 3.a Technologies utilisées

| Partie      | Outils               | Rôle                  |
| ----------- | -------------------- | --------------------- |
| UI          | React / Next.js      | Web / Mobile / TV     |
| Serveur     | Node.js              | API et logique métier |
| Données     | PostgreSQL / MongoDB | Comptes / Contenus    |
| Files       | Kafka                | Événements            |
| Cache       | Redis                | Rapidité              |
| Vidéos      | S3                   | Stockage              |
| Diffusion   | CloudFront           | CDN mondial           |
| Gestion     | Kubernetes           | Scalabilité           |
| Supervision | Prometheus / Grafana | Monitoring            |
| Sécurité    | OAuth2 / WAF         | Protection            |

---

### 3.b Pourquoi ces choix ?

* **Rapidité** : React, Node.js, Redis, CDN
* **Croissance** : auto-scaling Kubernetes
* **Fiabilité** : réplication, sauvegarde
* **Sécurité** : chiffrement, OAuth2, WAF
* **Coût réduit** : open source + cloud à la demande

---

### 3.c Hébergement AWS

| Composant    | Service       | Utilité        |
| ------------ | ------------- | -------------- |
| Serveurs     | EKS           | Conteneurs     |
| Base         | RDS           | Données        |
| Catalogue    | MongoDB Atlas | Métadonnées    |
| Cache        | ElastiCache   | Mémoire rapide |
| Messages     | MSK           | Kafka managé   |
| Vidéos       | S3            | Stockage       |
| Distribution | CloudFront    | CDN            |
| Sécurité     | WAF / KMS     | Protection     |

---

### 3.d Architecture simplifiée

* Connexion en HTTPS
* Vidéos : CloudFront → S3
* Requêtes (auth, paiement…) : Load Balancer → microservices
* Communication interne via Kafka
* Données stockées dans PostgreSQL, MongoDB, Redis

---

### 3.e Réponse aux exigences

| Besoin                    | Solution                     |
| ------------------------- | ---------------------------- |
| Gérer plus d’utilisateurs | Auto-scaling                 |
| Haute disponibilité       | Multi-serveurs + sauvegardes |
| Réponse rapide            | Cache + CDN                  |
| Sécurité                  | Chiffrement + WAF            |
| Pics de charge            | Kafka + scaling              |

---

## 4. Engagements de service

### 4.a Objectifs de performance

| Objectif        | Valeur   | Explication    |
| --------------- | -------- | -------------- |
| Disponibilité   | 99 %     | < 7h panne/an  |
| Réponse API     | < 200 ms | Rapidité       |
| Démarrage vidéo | < 2 s    | Lecture fluide |
| Erreurs         | < 0,5 %  | Stabilité      |
| Reprise         | < 1 h    | Résilience     |

---

### 4.b Sauvegardes et reprise

* **DB :** sauvegarde quotidienne
* **Vidéos :** hebdomadaire (S3 → Glacier)
* **Failover :** région secondaire automatique
* **Kafka :** messages persistants

---

### 4.c Déploiement automatisé (CI/CD)

* Tests unitaires et de sécurité
* Déploiement progressif sans coupure
* Validation sur environnement restreint avant prod

!['Pipeline CI/CD'](img/Pipeline_CI_CD.png)

---

### 4.d Surveillance

* **Prometheus / Grafana :** supervision en continu
* **Logs centralisés (ELK)** : diagnostic rapide
* **Alertes automatiques** : notifications critiques

---

Architecture globale du projet 

![](img/Architecture_globale.png)