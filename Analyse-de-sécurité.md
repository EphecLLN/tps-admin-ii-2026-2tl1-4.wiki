
# Analyse de sécurité

**Groupe :** 2Tl1-4
**Composition du groupe :** Arnaud Peeters, Mustafa Hasanov, Lucas Schenkel
**Date :** 22/5/26

### Déclaration d'usage de l'IA

Important : Décrivez ici précisément l'usage que vous avez fait d'outils IA (nom de l'outil et type d'usage).  Si un outil a été utilisé pour généré du texte, ce texte doit être explicitement identifié, et le prompt/conversation doit être référencé (ex : lien vers une page wiki contentant les échénages avec le chatbot).

---

## 1.  Présentation de l'infrastructure sécurisée

### 1.1. Schéma réseau

*Insérez ici votre schéma réseau clair et complet. Le schéma doit utiliser les conventions habituelles et identifier :*

<img width="665" height="495" alt="image" src="https://github.com/user-attachments/assets/59bd0906-6a6f-4aa5-9147-639587cabb22" />

### 1.2. Justification du schéma


```
Flux Internet (Ports 80/443) : Seul le trafic web est autorisé à atteindre le VPS.
Reverse Proxy (DMZ) : C'est le seul conteneur exposé au trafic externe (il agit comme un bouclier).
Serveur (Port 5000) : Il est invisible d'Internet et répond qu'au Proxy.
Base de Données (Port 3306) : Elle doit être isolé, elle n'est accessible que par le serveur.
Adresses IP (172.x.x.x) : Ce sont des ip publics.
```

### 2.3. Identification et description des flux

*Listez et décrivez tous les flux de données qui circulent dans l'architecture. Vous pouvez pour cela utiliser un tableau tel que celui ci-dessous.  
Une représentation des flux sous forme de flèches par dessus le schéma réseau est également nécessaire.*  

| Source           | Destination          | Protocole | Port     | Sens            | Justification            |
| :--------------- | :------------------- | :-------- | :------- | :-------------- | :----------------------- |
| [Ex: Client Web] | [DMZ - Web Server]   | HTTPS     | 443/tcp  | Entrant         | Accès utilisateur public |
| [Ex: Web Server] | [Zone Interne - App] | TCP       | 8080/tcp | Entrant/Sortant | Communication API        |
| ...              | ...                  | ...       | ...      | ...             | ...                      |

### 2.4. Analyse  des Flux

*Analysez ces flux sous l'angle de la sécurité.*

- *Quels flux sont nécessaires et pourquoi ?*
- *Quels flux ont été bloqués ou restreints pour réduire la surface d'attaque (principe du moindre privilège) ?*
- *Comment assurez-vous l'intégrité et la confidentialité de ces flux ?*

---

## 3. Analyse de Sécurité

### 3.1. Identification des Biens

- **Actif 1 :** VPS. Contient l'ensemble des containers de l'application
- **Actif 2 :** Application web. Points d'accès des utilisateurs
- **Actif 3 :** Base de données. Contient la liste des produits et la liste des commandes passées
- **Actif 4 :** API. Gère les requêtes et et accède à la base de données
- **Actif 5 :** Reverse-proxy. Gère le routage http/https

### 3.2. Analyse de risques


| #   | Bien            | Vulnérabilité                             | Menace                    | Probabilité | Impact                                         | Estimation du risque | Contre-mesure                                                 |
| --- | --------------- | ----------------------------------------- | ------------------------- | ----------- | ---------------------------------------------- | -------------------- | ------------------------------------------------------------- |
| 1   | Base de données | Défaillance du système de stockage        | Perte de données          | Moyenne     | Fort                                           | Elevé                | Backup hors site |
| 2   | Base de données | Fuite du mot de passe         | Récupération via docker inspect            | Moyenne      | Moyen (pas d'information critique dans la DB) | Moyen                | Ne pas mettre les mots de passe en variable d'environnement du container|
| 3   | Application web   | Mauvaise gestion de session | Vol de session, compte compromis | Fort| Fort | Elevé                | Authentification à 2 facteurs |
| 4   | API         | Endpoint non authentifiés| Accès non autorisé aux données| Fort | Moyenne| Elevé  | Authentification par token JWT |
| 5   | Reverse-proxy  | TLS mal configuré| Redirection de trafic| Moyenne| Moyenne| Elevé  | Optimiser la configuration du TLS|
| 6   | VPS         | Fuite de clé privée| Accès non autorisé à toute l'application| Faible| Critique| Critique| Mise en place d'une passphrase sur la clé privée|


### 3.3.  Choix des contre-mesures et risques résiduels

**Sélection des contre-mesures :**
-Mise en place d'une passphrase sur la clé privée
-Backups de la base données hors site
-Authentification JWT
-Authentification à 2 facteurs

**Risques résiduels  :**

-TLS mal configuré. Acceptable car il est tout de même mis en place
-Fuite de mot de passe de la base de données. Acceptable car i n'y a pas de données sensibles dedans et on va mettre en place des backups de celle-ci hors site.

---

## 4. Monitoring et maintenance

###  4.1. Monitoring (Surveillance continue)

* Centralisation des logs : Collecte et stockage externe des journaux (Reverse-proxy, API, SSH) pour pallier la volatilité de docker logs et permettre des audits.

* Surveillance des ressources : Monitoring de la charge du VPS (CPU, RAM, espace disque) et du statut (Up/Down) des conteneurs.

* Alerting : Configuration de notifications par mail (SMTP) pour les événements critiques : crash de conteneurs, attaques ciblées (via Fail2ban) ou expiration imminente du certificat TLS.

###  4.2. Maintenance (Sécurité à long terme)

* Gestion des mises à jour : Application régulière des patchs de sécurité sur le système hôte (VPS) et reconstruction périodique des images Docker pour mettre à jour les dépendances.

* Scan de vulnérabilités : Analyse des images Docker (ex. : avec Trivy) avant chaque déploiement pour repérer d'éventuelles failles connues (CVE).

* Tests et audits périodiques : Tests réels de restauration des backups de la base de données et revue semestrielle des accès (clés SSH, règles du pare-feu, mots de passe).

---

## 5. Continuité d'Activité et Reprise (BCP / DRP)

### 5.1. Plan de Continuité d'Activité (BCP)
Dans le cadre d'un hébergement sur un serveur VPS unique, la tolérance aux pannes est limitée (pas de haute disponibilité). Le BCP se concentre donc sur la réduction de l'impact :

* Communication : En cas de panne, modification du DNS pour rediriger temporairement le nom de domaine de WoodyToys vers une page statique de maintenance hébergée sur un autre serveur (ex: Github Pages).

* Organisation : Mise en place d'une procédure d'astreinte pour que l'équipe technique soit alertée (via l'alerting du point 4.1) et puisse lancer le DRP immédiatement.

### 5.2. Plan de Reprise après Sinistre (DRP)
Ce plan décrit la restauration de l'application (serveur HS, attaque ransomware, suppression accidentelle).

Objectifs :

* RTO (Recovery Time Objective) : 4 heures.

> Justification : C'est le temps maximum estimé pour provisionner un nouveau VPS, configurer la sécurité de base, tirer le code via Git et relancer les conteneurs Docker. Un arrêt plus long impacterait trop les ventes de WoodyToys.

* RPO (Recovery Point Objective) : 24 heures.

> Justification : Les données critiques (commandes des clients) peuvent être perdues sur une fenêtre maximale d'un jour. Un RPO plus court nécessiterait une infrastructure de réplication de base de données trop complexe pour le budget actuel.

**Stratégie de sauvegarde :**

* Quoi : Dump complet de la base de données (produits et commandes) et sauvegarde des fichiers de configuration spécifiques (.env, certificats TLS). Le code source et les fichiers docker-compose.yml sont déjà sauvés sur Github.

* Où : Externalisation des sauvegardes hors site (ex: un bucket S3 ou un autre serveur de stockage distant).

* Fréquence : Sauvegarde automatique toutes les nuits via une tâche automatisée (Cron).

Procédure de reprise (en cas de perte totale du VPS) :

1. Provisionnement : Louer et démarrer un nouveau VPS chez le fournisseur cloud.

2. Sécurisation : Appliquer la configuration de base (changement des mots de passe, clés SSH, configuration du pare-feu UFW).

3. Récupération du code : Cloner le repository Github contenant l'infrastructure as code (fichiers docker-compose, configurations).

4. Restauration des données : Télécharger le dernier backup de la base de données depuis le stockage externe et le réinjecter.

5. Déploiement : Relancer l'application complète via la commande docker compose up -d.

6. Redirection : Mettre à jour l'enregistrement DNS de WoodyToys pour qu'il pointe vers l'adresse IP du nouveau VPS.