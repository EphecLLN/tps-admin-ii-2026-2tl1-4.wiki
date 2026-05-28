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

```
services:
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

Pour créer une stack docker swarm à partir d'un docker-compose.yml (les images doivent déjà exister) : 

```docker stack deploy -c docker-compose.yml <NOM_DE_LA_STACK>```

# Mise en place d’une cache

Pour la mise en cache de certains résultats, nous avons modifié la fonction 'get_heavy()' dans fichier main.py comme ceci : 

```
@app.route('/api/misc/heavy', methods=['GET'])
def get_heavy():
    name = request.args.get('name')
    # Interroge la cache Redis pour voir s'il existe une clé correspondant à la variable name
    response = redis_db.get(name)
    if response is None : # La cache ne contient rien
        response = woody.make_some_heavy_computation(name) # Calcul de la réponse
        redis_db.setex(name, 60, response) # Mise en cache de la réponse pour 60 seconde
    # on rajoute la date pour pas que le resultat ne soit mis en cache par le browser
    return f'{datetime.now()}: {response}'
```

Ensuite nous avons mis à jour l'image du container api pour prendre ces modifications en compte. Et nous avons aussi modifié le fichier docker-compose.yml pour y ajouter le container de cache redis et mettre en place le healthcheck afin de vérifier que le container api fonctionne toujours(certains ports ont aussi été changés car c'est une nouvelle stack) : 

```
version: "3.9"

services:
  db:
    image: lucasschnkl/woody_database
    cap_add:
      - SYS_NICE
    restart: always
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    ports:
      - '3306:3306'

  api:
    image: lucasschnkl/woody_api
    restart: always
    depends_on:
      - "db"
      - "redis"
    deploy:
      replicas: 2
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/api/misc/time"]
      interval: 30s
      timeout: 10s
      retries: 3

  front:
    image: lucasschnkl/woody_front

  reverse:
    image: lucasschnkl/woody_rp
    ports:
      - "8081:8080"
    depends_on:
      - front
      - api

  redis:
    image: redis:7-alpine
    deploy:
      replicas: 1
```


