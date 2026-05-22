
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

- *Les couches hôtes et les couches conteneurisées.*
- *Les services et les liens réseaux*.
- *La segmentation en zone et les éventuels devices intermédiaires (FW)*.
- *Les liens réseaux ad-hoc.*
- *Les adresses IP et les ports.  Pour ces derniers, représentez également ceux qui sont publiés sur l'Internet.  

### 1.2. Justification du schéma

*Expliquez vos choix architecturaux. Pourquoi cette segmentation ? Pourquoi ces adresses IP ? Vous pouvez déjà faire le lien avec l'analyse de sécurité qui vient après.*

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

*Comment l'entreprise maintient-elle ses opérations en cas de perturbations ?*

### 5.2. Plan de Reprise après Sinistre (DRP)

*Comment restaurer l'application et les données après un incident majeur ?*

- **Objectifs :**
  - **RTO (Recovery Time Objective) : *valeur + justification*
  - **RPO (Recovery Point Objective) : *valeur + justification*
- **Stratégie de sauvegarde :**
- **Procédure de reprise :** *Décrivez ce que vous feriez concrètement si l'application utilisée dans les TPs est victime d'une attaque.  Comment rétablir le service?*  