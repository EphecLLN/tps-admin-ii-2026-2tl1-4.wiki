# Rapport de résolution de bug

**Nom du groupe :** 2TL1-4

**Auteurs du rapport :** HASANOV Mustafa, SCHENKEL Lucas, PETERS Arnaud

**Lien vers l'issue GitHub :** https://github.com/EphecLLN/tps-admin-ii-2026-2tl1-3/issues/2

Note : Il n'y a pas eu d'usage d'IA pour la résolution de ce bug

---

## 1. Retour sur la reproduction du bug

La reproduction du bug sur notre infrastructure s'est faite très rapidement. Après avoir cloné le dépôt, configuré le certificat SSL auto-signé demandé et exécuté la commande d'initialisation `docker compose up -d --build`, nous avons immédiatement constaté l'anomalie. La procédure fournie dans la description de l'issue était suffisante pour observer l'instabilité de l'infrastructure, mais l'analyse des causes racine a révélé des erreurs de configuration réseau majeures dans leur fichier d'orchestration.

---

## 2. Analyse du problème

### Premier symptôme : Erreur de syntaxe YAML au lancement de Docker Compose

**Commande :** Exécutée sur l'hôte de l'infrastructure de test :

```bash
docker compose up -d --build
```

**Résultat obtenu :**

```text
validating /home/arnaud/tps-admin-ii-2026-2tl1-3/tp6_web/docker-compose.yml: services.web.networks must be a array
```

**Conclusions :** Avant même de pouvoir analyser le comportement des conteneurs, le fichier `docker-compose.yml` du groupe contenait une erreur de syntaxe structurelle. La directive `networks` du service `web` n'était pas déclarée sous forme de tableau (oubli du tiret `-` réglementaire en YAML). Docker Compose a donc refusé de valider le fichier et de démarrer les services.

---

### Second symptôme : Crash immédiat du conteneur Web (Nginx) après correction syntaxique

**Commande :** Exécutée après avoir corrigé la syntaxe de la liste des réseaux :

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

**Conclusions :** Les conteneurs de la base de données (`db`) et de traitement PHP (`php`) fonctionnent correctement et restent actifs. En revanche, le conteneur du reverse proxy Nginx (`web`) s'arrête prématurément immédiatement après son démarrage avec un code d'erreur 1.

---

### Troisième symptôme : Analyse des logs d'erreurs du conteneur Nginx

**Commande :** Récupération de la sortie d'erreur du conteneur défaillant :

```bash
docker compose logs web
```

**Résultat obtenu :**

```text
web-1  | 2026/05/22 12:18:48 [emerg] 1#1: host not found in upstream "php" in /etc/nginx/nginx.conf:26
web-1  | nginx: [emerg] host not found in upstream "php" in /etc/nginx/nginx.conf:26
```

**Conclusions :** Lors de son initialisation, le processus Nginx analyse sa configuration. À la ligne 26 de son fichier `nginx.conf`, il rencontre la directive `fastcgi_pass php:9000;`. Nginx échoue à résoudre le nom d'hôte `"php"` via le résolveur DNS interne de Docker. Ne parvenant pas à localiser son serveur amont (upstream), le processus lève une erreur critique (`[emerg]`) et coupe instantanément le service.

---

### Quatrième symptôme : Analyse topologique de l'isolation réseau

**Commande :** Inspection approfondie de la section `networks` du service `php` dans le fichier `docker-compose.yml`.

**Résultat obtenu :** L'analyse statique montre que le service `php` est uniquement connecté au réseau `db_net`. Il lui manque l'interface vers le réseau frontal.

**Conclusions :** Le conteneur `php` est totalement isolé dans le réseau arrière de la base de données. Nginx (qui est sur le réseau `dmz`) n'a aucun moyen logique de le voir ni d'interagir avec lui, ce qui explique l'échec de la résolution DNS Docker.

---

## 3. Explication du problème

### Le bug en lui-même

Le bug provient d'un oubli critique de liaison réseau dans le fichier d'orchestration `docker-compose.yml`. Le groupe auteur a omis de déclarer le réseau `- dmz` dans la liste des réseaux du service `php`.

### L'explication

Conformément au schéma réseau sécurisé demandé pour ce TP :

1. Le client externe communique avec le proxy Nginx qui est positionné uniquement sur le réseau isolé `dmz`.
2. Nginx doit transférer les requêtes dynamiques au conteneur PHP-FPM (`php`). Pour ce faire, le conteneur `php` doit impérativement faire office de passerelle en possédant deux interfaces réseaux : une dans la `dmz` (pour écouter Nginx) et une dans le `db_net` (pour interroger la base de données).

L'oubli du réseau `- dmz` sur le service `php` a eu pour conséquence de casser le point de contact entre le proxy et le moteur de scripts. Le résolveur de Nginx n'a pas pu trouver le conteneur `php` sur son propre réseau `dmz`, provoquant une erreur fatale d'un point de vue de l'amont (upstream) et causant le crash en boucle du serveur frontal.

---

## 4. Correction du bug

La correction consiste à rétablir la fonction de passerelle du conteneur PHP en lui rattachant le réseau frontal orphelin.

### Étape 1 : Modification du fichier `docker-compose.yml`

Ouvrir le fichier d'orchestration et ajouter le réseau `- dmz` sous la section `networks` du service `php` :

```yaml
services:
  php:
    build:
      context: .
      dockerfile: php.Dockerfile
    env_file:
      - ./db.env
    networks:
      - dmz     # Rétablissement de la liaison avec le proxy Nginx (CORRECTION)
      - db_net  # Maintien de la liaison avec la base de données MariaDB
    volumes:
      - ./html:/var/www/html
```

### Étape 2 : Reconstruction complète de la pile Docker

Appliquer les changements et forcer la recréation des conteneurs pour écraser les anciennes configurations réseau :

```bash
docker compose up -d --build --force-recreate
```

---

## 5. Validation

### Procédure

Pour confirmer de façon stricte la résolution de l'incident et vérifier le respect de l'architecture de sécurité, nous suivons le protocole suivant :

- **Commande 1 :** Vérification de la stabilité des processus via `docker compose ps`. Tous les conteneurs doivent afficher le statut `Up`.
- **Commande 2 :** Validation de la connectivité et de la réponse HTTP locale à l'aide de la commande `curl`.

### Vérification

#### Étape 1 : Statut fonctionnel des conteneurs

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

*
<img width="1688" height="93" alt="Screenshot 2026-05-22 141408" src="https://github.com/user-attachments/assets/f0c2f852-f849-446a-816d-748cc1eb9efd" />
*

#### Étape 2 : Test de connectivité applicative de bout en bout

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

*
<img width="817" height="193" alt="Screenshot 2026-05-22 142350" src="https://github.com/user-attachments/assets/8d402945-76b7-46bc-8e8d-0789b487d456" />
*

### Conclusion de la validation

Le serveur proxy Nginx démarre désormais correctement et reste stable puisqu'il arrive à résoudre le conteneur PHP sur le réseau partagé `dmz`. L'accès au catalogue WoodyToys est opérationnel, et l'étanchéité de la base de données MariaDB (uniquement accessible par PHP via le réseau `db_net`) est pleinement préservée.