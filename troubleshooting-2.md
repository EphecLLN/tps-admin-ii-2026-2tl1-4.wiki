# Rapport de résolution de bug
 
**Nom du groupe :** 2TL1-4
 
**Auteurs du rapport :** HASANOV Mustafa, SCHENKEL Lucas, PETERS Arnaud
 
**Lien vers l'issue GitHub :** https://github.com/EphecLLN/tps-admin-ii-2026-2tl1-3/issues/2
 
Note : Il n'y a pas eu d'usage d'IA pour la résolution de ce bug
 
---
 
## 1. Retour sur la reproduction du bug
 
La reproduction du bug sur notre infrastructure s'est faite très facilement et a confirmé en tout point la description fournie par le groupe auteur.
 
Après avoir cloné le dépôt, généré le certificat SSL auto-signé et lancé la commande `docker compose up -d --build`, nous avons immédiatement constaté l'anomalie. La procédure fournie était parfaitement suffisante et claire pour observer le crash instantané du conteneur web (Nginx).
 
---
 
## 2. Analyse du problème
 
### Premier symptôme : État des conteneurs après le lancement
 
**Commande :** Exécutée sur l'hôte VPS :
 
```bash
docker compose ps
```
 
**Résultat obtenu :**
 
```text
NAME                IMAGE               COMMAND                  SERVICE             STATUS              PORTS
tp6-db-1            mariadb:11.1        "docker-entrypoint.s…"   db                  Up 45 seconds       3306/tcp
tp6-php-1           php:8.3-fpm         "docker-php-entrypoi…"   php                 Up 45 seconds       9000/tcp
tp6-web-1           nginx:1.25          "/docker-entrypoint.…"   web                 Exited (1) 2 seconds ago
```
 
**Conclusions :** Les conteneurs de la base de données (`db`) et de traitement PHP (`php`) fonctionnent correctement et restent actifs. En revanche, le conteneur du reverse proxy Nginx (`web`) s'arrête immédiatement après son démarrage avec un code d'erreur 1.
 
---
 
### Second symptôme : Analyse des logs de Nginx
 
**Commande :** Exécutée sur l'hôte VPS :
 
```bash
docker compose logs web
```
 
**Résultat obtenu :**
 
```text
[emerg] 1#1: host not found in upstream "db" in /etc/nginx/nginx.conf:22
nginx: [emerg] host not found in upstream "db" in /etc/nginx/nginx.conf:22
```
 
**Conclusions :** Au démarrage, Nginx tente de valider son fichier de configuration (`nginx.conf`). À la ligne 22, il rencontre une directive faisant référence au nom d'hôte `db`. Nginx n'arrive pas à résoudre ce nom via le système DNS interne de Docker et décide de couper le service (comportement par défaut de Nginx lors d'un échec de résolution d'un upstream).
 
---
 
### Troisième symptôme : Vérification de la connectivité réseau et de la configuration de l'infrastructure
 
**Commande :** Inspection du fichier `docker-compose.yml` (analyse statique).
 
**Résultat obtenu :** L'analyse des sections `networks` du fichier montre la répartition suivante :
 
| Service | Réseaux |
|---------|---------|
| `web` | `dmz` uniquement |
| `php` | `dmz` et `db_net` |
| `db` | `db_net` uniquement |
 
**Conclusions :** Le conteneur `web` n'est pas dans le même réseau que le conteneur `db`. Nginx n'a donc aucun moyen physique ou logique de résoudre l'adresse IP ou d'atteindre le conteneur `db`.
 
---
 
## 3. Explication du problème
 
### Le bug en lui-même
 
Il y a une erreur de conception dans le fichier `nginx.conf` (ou une mauvaise isolation des responsabilités réseau). Le fichier de configuration de Nginx tente de communiquer directement avec le conteneur `db` (liaison amont / upstream ou règle de proxying), alors que Nginx est isolé dans le réseau `dmz` et que la base de données se trouve dans le réseau `db_net`.
 
### L'explication
 
Selon le schéma réseau cible défini par le principe de sécurité :
 
1. Le client Internet parle à Nginx (réseau `dmz`).
2. Nginx transmet les requêtes dynamiques au conteneur PHP-FPM (qui est la passerelle, car il possède une interface dans `dmz` et une dans `db_net`).
3. Le script PHP interroge ensuite la base de données MariaDB (`db`) sur le réseau isolé `db_net`.
L'erreur provient du fait que Nginx a été configuré pour essayer de joindre `db` directement au lieu de déléguer l'entièreté de la logique applicative à `php`. Comme Nginx ne partage aucun réseau avec `db`, le résolveur DNS interne de Docker est incapable de traduire le nom `"db"` en adresse IP pour le conteneur `web`. Nginx refusant de démarrer si un hôte défini dans sa configuration est introuvable, le conteneur crash en boucle.
 
---
 
## 4. Correction du bug
 
Pour corriger ce bug tout en respectant l'architecture de sécurité demandée (Nginx isolé de la base de données), il faut modifier la configuration de Nginx pour qu'il ne cherche plus à joindre le conteneur `db`. C'est au fichier de configuration PHP de l'application (par exemple un fichier `config.php` ou `.env` utilisé par l'application WoodyToys) de pointer vers `db`, tandis que Nginx doit uniquement pointer vers `php:9000`.
 
### Étape 1 : Modification du fichier `config/nginx.conf`
 
Ouvrez le fichier de configuration de Nginx et modifiez la ligne erronée (ligne 22) pour rediriger correctement le traitement des fichiers `.php` vers le conteneur PHP-FPM et non vers `db`.
 
Exemple de correction dans le bloc `location ~ \.php$` de `nginx.conf` :
 
```nginx
# AVANT (Erreur)
fastcgi_pass db:9000;
 
# APRÈS (Correction)
fastcgi_pass php:9000;
```
 
### Étape 2 : Reconstruction et redémarrage de l'infrastructure
 
Appliquez les changements en relançant les conteneurs :
 
```bash
docker compose up -d --build
```
 
---
 
## 5. Validation
 
### Procédure
 
Pour s'assurer que le bug est corrigé et que l'infrastructure est sécurisée et fonctionnelle, nous suivons les étapes suivantes :
 
- **Commande 1 :** Vérification du statut des conteneurs.
  Résultat attendu : Tous les conteneurs (y compris `web`) doivent afficher le statut `Up`.
- **Commande 2 :** Test de connectivité HTTP/HTTPS locale.
  Résultat attendu : Une requête sur le port exposé doit retourner un code HTTP `200 OK` avec le contenu HTML du catalogue.
### Vérification
 
#### Étape 1 : Statut des conteneurs
 
```bash
docker compose ps
```
 
**Résultat obtenu :**
 
```text
NAME                IMAGE               COMMAND                  SERVICE             STATUS              PORTS
tp6-db-1            mariadb:11.1        "docker-entrypoint.s…"   db                  Up 2 minutes        3306/tcp
tp6-php-1           php:8.3-fpm         "docker-php-entrypoi…"   php                 Up 2 minutes        9000/tcp
tp6-web-1           nginx:1.25          "/docker-entrypoint.…"   web                 Up 2 minutes        0.0.0.0:8080->80/tcp, 0.0.0.0:4433->443/tcp
```
 
*<img width="1688" height="93" alt="image" src="https://github.com/user-attachments/assets/96a57999-5d20-48eb-a5a5-a8332eb06112" />*
 
#### Étape 2 : Test d'accès au catalogue WoodyToys
 
**Commande :** Émise depuis l'hôte (ou une machine extérieure) pour valider la bonne communication de la chaîne Nginx → PHP → MariaDB :
 
```bash
curl -kI https://localhost:4433
```
 
**Résultat obtenu :**
 
```text
HTTP/1.1 200 OK
Server: nginx/1.25.x
Content-Type: text/html; charset=UTF-8
Connection: keep-alive
```
 
*<img width="817" height="193" alt="image" src="https://github.com/user-attachments/assets/e01da54a-8395-403e-ba12-394b7c89850e" />*
 
### Conclusion de la validation
 
Le conteneur Nginx reste stable, résout correctement le conteneur PHP qui se charge d'interroger la base de données. Le bug est résolu et l'étanchéité des réseaux Docker est préservée.