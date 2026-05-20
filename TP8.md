## TP8 : Haute disponibilité et optimisation des performances [Version courte]

**Noms des auteurs :** Lucas Schenkel 
**Date de réalisation :** 20/05/2026 

---

# 1. Découverte Docker Swarm

Il faut d'abord définir un hostname pour faciliter les opérations suivantes :

`sudo hostnamectl set-hostname <votre hostname>`

Pour initier un docker swarm, il faut taper cette commande sur 1 des vps :

```docker swarm init```

Sur ce même vps, taper cette commande permet de voir le token permettant aux autres de rejoindre le docker swarm en tant que manager : 

```docker swarm join-token manager```

Taper cette commande pour rejoindre un docker swarm : 

```docker swarm join --token=<TOKEN>```

Pour voir si votre docker host fait bien partie d'un docker swarm : 

```docker info```

Uniquement un manager peut taper ces commande : 

```docker node ls``` pour lister les nodes
```docker node promote``` pour passer un node manager
```docker node demote``` pour passer un node worker

```docker node update --availability drain <NODE>``` ne déploie plus de docker swarm sur cette machine et arrête ceux en cours

```docker node update --availability pause <NODE>``` ne déploie plus de docker swarm sur cette machine mais laisse tourner ceux en cours

```docker node update --availability active <NODE>``` permet de faire tourner des docker swarm sur cette machine


Pour lancer un docker swarm :

```docker service create --name <NOM> -p <PORT_VPS>:<PORT_CONTAINER> --replicas <NBR_DE_CONTAINER> USERNAME_DOCKER_HUB/<IMAGE>:<VERSION>```

Sur quels nodes va être exécuté ce service ?

Les containers vont être répartis équitablement entre les nodes en fonction des disponibilités (active) et des ressources (CPU, RAM...)

Pour changer le nombre de container dans le docker swarm : 

```docker service scale <votre_service>=3```

Pour mettre à jour le docker swarm avec une nouvelle image : 

```docker service update --image=<votre_nouvelle_image> <votre_service>```
---

# 2. Un nouveau service Web pour WoodyToys

## 2.1. Découverte de l’application

J'ai modifié le port du reverse proxy car le 80 était déjà occupé et fichier docker-compose.yml car la 1ère ligne "version" posait problème : 

```services:
  db:
    build: ./database
    cap_add:
      - SYS_NICE
    restart: always
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    ports:
      - '3306:3306'

  api:
    build: ./api
    restart: always
    links:
      - "db"

  front:
    build: ./front

  reverse:
    build: ./reverse-proxy
    ports:
      - "8080:8080"
    depends_on:
      - front
      - api
```
Avec ce docker-compose.yml je parviens à voir le site en précisant le port 8080

## Déploiement de l’application sur Docker Swarm

### Procédure technique pas à pas pour refaire la manipulation :

1. Ouvrir le fichier `docker-compose.yaml` : `nano ~/server/docker-compose.yaml`.

2. Dans la section du service de base de données (`db`), supprimer la section `ports:` qui exposait `"3306:3306"` vers l'extérieur.

3. Créer un réseau Docker interne isolé en bas du fichier et l'attribuer uniquement à PHP et MariaDB.
   **Extrait du `docker-compose.yaml` pour reproduire l'isolation :**
   
   
   ```
   services:
   
     db:
       image: mariadb:11.4
       container_name: mariadb-service
       restart: always
       networks:
         - db_net
       volumes:
         - ./php/db/woodytoys.sql:/docker-entrypoint-initdb.d/woodytoys.sql
         - ./php/db/my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf
         - ./php/db/data:/var/lib/mysql
       environment:
         MYSQL_DATABASE: ${DB_NAME}
         MYSQL_USER: ${DB_USER}
         MYSQL_PASSWORD: ${DB_PASS}
         MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD:-root_password_secours}
   # php
     php:
       build: ./php
       container_name: php-service
       networks:
         - dmz
       environment:
         DB_HOST: ${DB_HOST}
         DB_NAME: ${DB_NAME}
         DB_USER: ${DB_USER}
         DB_PASS: ${DB_PASS}
       volumes:
         - ./web/html/www:/var/www/html/www
       depends_on:
         - db
   
   
   # Service Web (Nginx)
     web:
       build: ./web
       container_name: nginx-service
       ports:
         - "80:80"
       networks:
         - dmz
   ```
   
   Redémarrer l'infrastructure : `docker compose down && docker compose up -d`.
   
   

4. Établir manuellement le pont réseau requis entre l'interpréteur PHP et la base de données (étape indispensable à chaque démarrage de l'infrastructure a cause d'erreur) :

Bash

```
docker network connect server_db_net php-service
```

### Procédure de validation de l'isolation :

- **Depuis l'extérieur (PC physique) :** Exécuter un scan de port : `nmap -p 3306 www.l1-4.ephec-ti.be`. Le port doit apparaître comme `closed` ou `filtered`.

- **Depuis le conteneur Nginx (`nginx-service`) :** Tenter d'interroger le conteneur de base de données pour vérifier l'étanchéité de la DMZ :
  
  Bash
  
  ```
  docker compose exec nginx-service ping mariadb-service
  ```
  
  *Résultat attendu :* `Ping: unknown host` ou `Host Unreachable`.

## 3.2. Configuration d'un utilisateur non privilégié

- ### Procédure technique pas à pas pour refaire la manipulation :
  
  1. Modifier le script d'initialisation de la base de données `woodytoys.sql` (situé dans /home/commun/server/php/db) pour y intégrer la création d'un utilisateur applicatif restreint disposant uniquement des droits de lecture (`SELECT`).
  
  **Script `woodytoys.sql` complet pour reproduire la configuration :**
  
  SQL
  
  ```
  CREATE DATABASE IF NOT EXISTS woodytoys;
  USE woodytoys;
  
  CREATE TABLE IF NOT EXISTS products (
    id mediumint(8) unsigned NOT NULL auto_increment,
    product_name varchar(255) default NULL,
    product_price varchar(255) default NULL,
    PRIMARY KEY (id)
  ) AUTO_INCREMENT=1;
  
  INSERT INTO products (product_name,product_price) VALUES 
    ("Set de 100 cubes multicolores","50"),
    ("Yoyo","10"),
    ("Circuit de billes","75"),
    ("Arc à flèches","20"),
    ("Maison de poupées","150");
  
  /* Suppression des privilèges excessifs et création du compte restreint */
  CREATE USER IF NOT EXISTS 'utilisateur'@'php' IDENTIFIED BY 'MDPUtilisateurDB';
  GRANT SELECT ON `woodytoys`.* TO 'utilisateur'@'php';
  FLUSH PRIVILEGES;
  ```

- 2. Mettre à jour le fichier de configuration de l'application PHP (votre script de connexion de l'application WoodyToys) pour remplacer les anciennes connexions `root` par les nouveaux identifiants :
     
     - **Hôte :** `mariadb-service`
     
     - **Utilisateur :** `utilisateur`
     
     - **Mot de passe :** `MDPUtilisateurDB`
  
  ### Procédure de validation des privilèges :
  
  Tenter d'exécuter une requête destructive en simulant l'identité du serveur web PHP directement dans le conteneur :
  
  Bash
  
  ```
  docker compose exec mariadb-service mariadb -u utilisateur -pMDPUtilisateurDB -e "DELETE FROM woodytoys.products WHERE id=1;"
  ```
  
  *Résultat attendu :* Le moteur lève une erreur de privilèges immédiate :
  
  `ERROR 1142 (42000): DELETE command denied to user 'utilisateur'@'php' for table 'products'`
  
  - ## 3.3.  Backup de la DB

- ### Procédure technique pas à pas pour refaire la manipulation :
  
  1. Sur la machine hôte (VPS), créer un répertoire dédié aux sauvegardes : `mkdir -p ~/server/backup`.
  
  2. Exécuter la commande d'extraction `mariadb-dump` à chaud à travers le conteneur actif, puis rediriger le flux de sortie vers un fichier horodaté à l'aide de la variable système `$(date +%F)` :
  
  Bash
  
  ```
  docker compose exec mariadb-service mariadb-dump -u root -p[PASSWORD_ROOT_DB] woodytoys > ~/server/backup/woodytoys_backup_$(date +%F).sql
  ```
  
  3. Pour restaurer ce backup en cas de problème, la commande est :
  
  Bash
  
  ```
  docker compose exec -T mariadb-service mariadb -u root -p[PASSWORD_ROOT_DB] woodytoys < ~/server/backup
  ```

## 3.4. Logs de la DB

- Pour avoir acces au logs de la DB
  
  ```
  docker logs mariadb-service
  ```
  
  *(Pour une écoute active en temps réel, utiliser : `docker logs -f mariadb-service`)*.

# 4. Sécurisation des communications avec HTTPS

## 4.1. HTTPS via un certificat auto-signé

### 4.1.1. Génération du certificat auto-signé avec OpenSSL

<img width="1897" height="873" alt="Screenshot 2026-05-14 162304" src="https://github.com/user-attachments/assets/cf464142-0cb8-4abd-9fc7-d6327c6f356d" />

### Procédure technique pour refaire la manipulation :

1. Aller dans le dossier des certificats de Nginx sur l'hôte : `cd ~/server/web/certificate`.

2. Générer le couple clé privée / certificat X.509 (valable 365 jours) via l'utilitaire OpenSSL :

Bash

```
sudo openssl req -nodes -newkey rsa:4096 -keyout nginx-selfsigned.key -out nginx-selfsigned.csr
sudo openssl x509 -signkey nginx-selfsigned.key -in nginx-selfsigned.csr -req -days 365 -out nginx-selfsigned.crt
```

*Note importante lors de la génération :* Renseigner impérativement le domaine exact `www.l1-4.ephec-ti.be` lors de la question relative au **Common Name (CN)**.



3. Fixer les permissions de lecture sur l'hôte pour s'assurer que le conteneur Docker (qui s'exécute sous l'utilisateur restreint `nginx`) possède le droit de lire les fichiers :

Bash

```
sudo chmod 644 ~/server/web/certificate/nginx-selfsigned.key
sudo chmod 644 ~/server/web/certificate/nginx-selfsigned.crt
```

> **Que pense votre navigateur du certificat utilisé ? Pourquoi ? Expliquez la problématique qui est ici mise en évidence.**
> 
> Le navigateur bloque l'accès et affiche un écran d'alerte rouge d'une grande sévérité (`ERR_CERT_AUTHORITY_INVALID`).
> 
> **Pourquoi ?** Le certificat est **auto-signé** (`self-signed`). Le navigateur possède un magasin d'Autorités de Certification (CA) publiques de confiance (comme Let's Encrypt ou DigiCert). N'ayant aucune trace de l'autorité qui a signé ce certificat, il considère la connexion comme potentiellement frauduleuse.
> 
> **Problématique mise en évidence :** L'auto-signature chiffre le contenu, mais **n'authentifie pas l'identité du serveur**. N'importe quel attaquant peut générer un certificat auto-signé en usurpant l'identité d'un site légitime, exposant les utilisateurs à des attaques de type *Man-In-The-Middle (MITM)*.

### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost ```www```

- ### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost `www`
  
  ### Procédure technique pas à pas pour refaire la manipulation :
  1. Configurer le partage des fichiers dans `docker-compose.yaml` sous le service `web` :
  
  YAML
  
  ```
      volumes:
        - ./web/html:/var/www/html
        - ./web/certificate:/etc/nginx/ssl
        - ./web/config/nginx.conf:/etc/nginx/nginx.conf # Remplace la config d'origine
  ```
  
  2. Ouvrir le fichier de configuration Nginx : `nano ~/server/web/config/nginx.conf`.
  
  3. Déclarer le bloc de redirection HTTP (port 80) et le bloc sécurisé HTTPS (port 443). **Attention : chaque directive doit impérativement se terminer par un point-virgule (`;`)** sous peine de faire crasher Nginx.
  
  **Configuration de référence du `nginx.conf` :**
  
  Nginx
  
  ```
  http {
      include       mime.types;
      default_type  application/octet-stream;
  
      server {
          listen 80;
          server_name www.l1-4.ephec-ti.be;
          return 301 https://$host$request_uri; # Redirection permanente forcée
      }
  
      server {
          listen 443 ssl;
          server_name www.l1-4.ephec-ti.be;
  
          ssl_certificate /etc/nginx/ssl/nginx-selfsigned.crt;
          ssl_certificate_key /etc/nginx/ssl/nginx-selfsigned.key;
  
          root /var/www/html/www;
          index index.html index.htm index.php;
  
          location / {
               try_files $uri $uri/ =404;
          }
  
          location ~* \.php$ {
              fastcgi_pass php:9000;
              include fastcgi_params;
              fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
          }
      }
  }
  ```
  
  4. Ouvrir le port sur le pare-feu du VPS : `sudo ufw allow 443/tcp`.
  
  5. Redémarrer proprement l'infrastructure complète pour instancier les volumes et le port 443 :
  
  Bash
  
  ```
  docker compose down && docker compose up -d && docker network connect server_db_net php-service
  ```

<img width="1064" height="501" alt="Screenshot 2026-05-14 162838" src="https://github.com/user-attachments/assets/89c6bf52-1984-475b-8e0b-d1f77029d265" />


avant que je fasse la certification il y avait le cadenas rouge

## 4.2. Obtention d'un certificat Let's Encrypt pour le site ```www```

### Procédure technique pas à pas pour refaire la manipulation :

1. Créer un volume Docker nommé global nommé `server_certbot_challenge` dans `docker-compose.yaml` et le lier au conteneur Nginx sur `/var/www/certbot`. Cela permet d'isoler le challenge d'authentification.

2. Ajouter le passe-droit du challenge ACME dans **les deux blocs** (port 80 et port 443) de votre `nginx.conf` :

Nginx

```
location /.well-known/acme-challenge/ {
    root /var/www/certbot;
    allow all;
}
```

3. Recharger la configuration de Nginx : `docker compose exec nginx-service nginx -s reload`.

4. Exécuter le conteneur éphémère officiel Certbot en rattachant le dossier des certificats (`/etc/letsencrypt`) et le volume partagé du challenge (`/var/www/certbot`) :

Bash

```
docker run --rm --name certbot \
  -v "/home/commun/server/web/certificate:/etc/letsencrypt" \
  -v "server_certbot_challenge:/var/www/certbot" \
  certbot/certbot certonly --webroot \
  --webroot-path=/var/www/certbot \
  --email arnaud.peeters@student.ephec.be \
  --agree-tos --no-eff-email \
  -d www.l1-4.ephec-ti.be
```

5. Une fois le message de succès obtenu, modifier à nouveau `nginx.conf` pour basculer sur les clés officielles :

Nginx

```
ssl_certificate /etc/nginx/ssl/live/www.l1-4.ephec-ti.be/fullchain.pem;
ssl_certificate_key /etc/nginx/ssl/live/www.l1-4.ephec-ti.be/privkey.pem;
```

6. Redémarrer l'infrastructure : `docker compose down && docker compose up -d && docker network connect server_db_net php-service`.
   
   ### Réponses aux questions :
   
   #### 1. Examen des logs de génération
   - **Challenges ACME et token :** Let's Encrypt utilise le challenge **HTTP-01** (dépôt d'un fichier cryptographique dans un sous-dossier web). Le token est une chaîne de caractères aléatoire unique générée pour la session de vérification.
   
   - **Configuration Nginx temporaire :** En mode `--webroot`, Certbot ne modifie pas Nginx. Il utilise l'infrastructure existante pour servir le jeton via la directive `location /.well-known/acme-challenge/` pointant vers notre volume partagé.
   
   - **URL du token :** Le serveur distant de Let's Encrypt vient requêter l'adresse :
     
     `https://www.l1-4.ephec-ti.be/.well-known/acme-challenge/[TOKEN]`
   
   - **Composition du certificat reçu :** Le fichier reçu (`fullchain.pem`) se compose de **deux blocs distincts** de certificats encodés en Base64 : le certificat propre au domaine et le certificat intermédiaire de l'autorité émettrice.
   
   - **Stockage des fichiers :** Les clés réelles et certificats finaux sont stockés dans le volume de l'hôte à l'emplacement :
     
     `/home/commun/server/web/certificate/live/www.l1-4.ephec-ti.be/`
   
   #### 2. Vérification de la configuration `nginx`
   
   Les chemins des directives `ssl_certificate` et `ssl_certificate_key` ont été modifiés pour pointer vers les fichiers Let's Encrypt officiels (voir étape 5 de la procédure).
   
   #### 3. Vérification sur le navigateur
   
   L'écran d'alerte rouge a disparu. Un **cadenas fermé** s'affiche dans la barre d'adresse. L'inspection indique que le certificat est valide et délivré par l'autorité reconnue mondiale *Let's Encrypt*.
   
   #### 4. Examen du certificat avec l'outil OpenSSL
   
   Exécuter la commande suivante sur le VPS :
   
   Bash
   
   ```
   openssl x509 -in ~/server/web/certificate/live/www.l1-4.ephec-ti.be/fullchain.pem -text -noout | grep -i "Issuer"
   ```
   
   *Résultat de l'analyse :* Le champ affiche de manière explicite `Issuer: C = US, O = Let's Encrypt, CN = R3`, validant formellement l'authenticité de la signature de la CA.
   
   #### 5. Statut HTTPS du second Virtual Host (`blog.l1-4.ephec-ti.be`)
   
   - **Que se passe-t-il ?** Le site `blog` est resté configuré sur le port 80. Une tentative d'accès explicite en HTTPS provoque une erreur de sécurité de type *Mismatched Common Name*. Nginx renvoie le seul certificat qu'il possède pour le port 443, qui appartient exclusivement à `www.l1-4.ephec-ti.be`.
   
   - **Comment corriger cela ?** Il faut modifier la commande Certbot pour demander un certificat **Multi-Domaine (SAN)** en ajoutant l'argument `-d blog.l1-4.ephec-ti.be`, puis configurer un bloc d'écoute `listen 443 ssl;` dédié au blog dans le fichier `nginx.conf`.

## 4.3.  Obtention manuelle d'un certificat pour le domaine

Si vous avez réalisé l'obtention d'un certificat wildcard, documentez la procédure et prouvez qu'elle fonctionne sur votre domaine (par ex. via des screenshots). 

## fichiers
### docker-compose.yaml
```
services:

  db:
    image: mariadb:11.4
    container_name: mariadb-service
    restart: always
    networks:
      - db_net
    volumes:
      - ./php/db/woodytoys.sql:/docker-entrypoint-initdb.d/woodytoys.sql
      - ./php/db/my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf
      - ./php/db/data:/var/lib/mysql
    environment:
      MYSQL_DATABASE: ${DB_NAME}
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASS}
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD:-root_password_secours}
# php
  php:
    build: ./php
    container_name: php-service
    networks:
      - dmz
    environment:
      DB_HOST: ${DB_HOST}
      DB_NAME: ${DB_NAME}
      DB_USER: ${DB_USER}
      DB_PASS: ${DB_PASS}
    volumes:
      - ./web/html/www:/var/www/html/www
    depends_on:
      - db


# Service Web (Nginx)
  web:
    build: ./web
    container_name: nginx-service
    ports:
      - "80:80"
      - "443:443"
    networks:
      - dmz
    volumes:
      - ./web/html:/var/www/html
      - ./web/certificate:/etc/nginx/ssl
      - ./web/config/nginx.conf:/etc/nginx/nginx.conf
```
### nginx.conf
```
events {
    worker_connections 1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    #pr les logs
    log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status '
                                   '"$request" $body_bytes_sent';

    #pr les logs aussi
    access_log /dev/stdout log_per_virtualhost;

    #REDIR AUTO : HTTP -> HTTPS (www)
    server {
        listen 80;
        server_name www.l1-4.ephec-ti.be;

        #pr Certbot
        location /.well-known/acme-challenge/ {
            root /var/www/certbot;
            allow all;
        }

        location / {
            return 301 https://$host$request_uri;
        }
    }

    #SECURISE : HTTPS (www)
    server {
        listen 443 ssl;
        server_name www.l1-4.ephec-ti.be;

        location /.well-known/acme-challenge/ {
            root /var/www/certbot;
            allow all;
        }

        # Emplacement des 3 fichiers de certificat
        ssl_certificate /etc/nginx/ssl/live/www.l1-4.ephec-ti.be/fullchain.pem;
        ssl_certificate_key /etc/nginx/ssl/live/www.l1-4.ephec-ti.be/privkey.pem;

        root /var/www/html/www;
        index index.html index.htm index.php;

        location / {
             try_files $uri $uri/ =404;
        }

        #location en dessous est pr php, si besoin le mettre dans blog en changeant l'empacement (remplacer www par blog)
        location ~* \.php$ {
            fastcgi_pass php:9000;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }

    #BLOC DU BLOG (Reste sur le port 80 pour l'inst)
    server {
        listen 80;
        server_name blog.l1-4.ephec-ti.be;

        location / {
            root /var/www/html/blog;
            index index.html index.htm;
        }
    }
}

```
