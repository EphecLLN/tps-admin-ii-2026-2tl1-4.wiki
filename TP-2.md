# TP2 : Suite de la découverte de Docker

Noms des auteurs :  Lucas Schenkel
Date de réalisation : 12/4/26

## 1. Les volumes Docker

Documentez les commandes importantes de cette section.

`docker run  -p 80:80 --name web --mount type=bind,source="$(pwd)"/html,target=/usr/share/nginx/html/ <image>` : permet de créer un bind mount

`docker run  -p 80:80 --name web-volume --mount source=mon-volume,target=/usr/share/nginx/html/ <image>` : permet de créer un container et un volume associé s'il existe pas déjà

`docker volume create <nom du container>` : permet de créer un volume manuellement


Quelles sont les différences entre les deux types de volumes utilisés ici ?  Dans quel cas utiliser l'un plutôt que l'autre? 

Bind mount permet de lier un dossier du vps à un dossier du container alors que pour le docker volume, c'est docker qui gère

## 2. Les réseaux Docker

Documentez les commandes importantes de cette section. 

``docker run --net=<nom du réseau> --name=<nom> <image>`` : créer un container et y associe un réseau

``docker network create <nom du réseau>`` : permet de créer manuellement un réseau

``docker network create --subnet=<ip réseau>/24 <nom du réseau>`` : permet de définir l'adressage ip soit même lors de la création d'un réseau

``docker run --net <réseau> --name <nom> --ip "10.10.10.10" <image>`` : permet de mettre un ip spécifique lors de la création d'un container

### 2.1. Réseau par défaut

1.  Quelles sont les interfaces réseau et adresses IP de chaque container? Vous pouvez trouvez cette information soit depuis l'hôte avec un ```docker inspect```(cfr TP1), soit depuis le container lui-même.  Note dans ce dernier cas : Si la commande ```ip addr```n'est pas disponible, installez le package ```iproute2```. 

Les adresses des 2 containers sont 172.17.0.3 et 172.17.0.4

2. Les containers peuvent-ils se joindre via ```ping``` ? 

Les containers peuvent se ping l'un l'autre

3. Les containers ont-ils accès à Internet ? 

Les containers ont tous les 2 accès à Internet, c'est vérifiable grâce à la commande : ``ping 8.8.8.8``

4. Est-ce une bonne idée d'utiliser ce réseau par défaut?  Quels en sont les avantages et les inconvénients ?  

Non car les containers ne sont pas isolés les uns par rapport aux autres ce qui peut représenter une faille de sécurité.

### 2.2. Réseaux définis par l'utilisateur 

1. Le nouveau container ajouté sur le réseau ```my-net``` peut-il contacter les deux précédents (liés au réseau bridge par défaut)?  A-t-il accès à Internet?

Le nouveau container peut contacter Internet mais pas les autres containers car il est en 172.20.0.2 contrairement aux autre qui sont en 172.17.0.3 et 172.17.0.4

2. Quels sont les différences entre ce nouveau réseau et le bridge par défaut?  Quels en sont les avantages et inconvénients ? 

Créer un réseau permet d'organiser et d'isoler des applications

## 3. Docker-compose

1. Qu'avez-vous observé lors de cette première expérience avec Docker Compose ?  Faites un court bilan sur base de screenshots. 

Les containers reçoivent automatiquement un préfixe sur base du nom définit au début du docker-compse.yml :
<img width="1452" height="147" alt="image" src="https://github.com/user-attachments/assets/8934f9a5-5e09-44d0-bf18-07226ae86d74" />

Leurs pages html sont bien partagées :

<img width="701" height="185" alt="image" src="https://github.com/user-attachments/assets/d02eff45-2f38-4f01-86e8-276febdef544" />
<img width="693" height="173" alt="image" src="https://github.com/user-attachments/assets/451aa594-a210-41ab-b523-370a0327afcf" />

2. Documentez les commandes importantes. 

La création d'un fichier docker-compose.yml : 

```
version: "3"
name: tp2
services:
  web1:
    image: custom-nginx  
    ports:
      - 80:80    
    networks:
      - my-net  
    volumes: 
      - web-volume:/usr/share/nginx/html/
  web2: 
    image: custom-nginx
    ports:
      - 81:80
    volumes:
      - web-volume:/usr/share/nginx/html/
    networks:
      - my-net
volumes:
  web-volume:

networks:
  my-net: 
    driver: bridge 
    ipam: 
      config: 
        - subnet: 10.0.1.0/24
```

`export DOCKER_API_VERSION=1.41` : si jamais une erreur dû à la version de l'api docker apparait

``docker-compose up`` : lancer l'infrastructure 

``docker-compose down`` : éteindre les containers de l'infrastructure

## 4. Exercices récapitulatifs

### 4.1. Mise en application simple

 Votre infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 

### 4.2. Exemple du cours théorique

1. Dans cette infrastructure, comment les données sont-elles partagées?  Via des Bind Mounts ou des Volumes?  Pourquoi ? 
2. Quels sont les spécificités de chaque container? 
3. Une fois démarrée, l'infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 


### 4.3. Exemple du tutoriel Docker

1. Quelles sont vos observations suite à la réalisation de ce tutoriel ? 
2. Sur quelle base les containers sont-ils lancés ? 
3. Qu'avez-vous appris de nouveau ? 

