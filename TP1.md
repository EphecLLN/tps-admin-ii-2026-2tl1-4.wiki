
Noms des auteurs :  Lucas Schenkel
Date de réalisation : 12/4/26


## 1. Premier container

### 1.1. Hello World 

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande? 

Un message de Docker s'affiche pour nous expliquer que Docker est bien installé

### 1.2.  Observer un container


Retrouvez les informations suivantes sur le container lancé précédemment : 
1. Quel est son identifiant ? 
L'identifiant complet du container est e3e458e5e080c4b90525dcaf99a9b2bca945b9e1825d8fc4abce7d814bae1f3b
2. Quel est son nom ? 

Son nom est "cool_hamilton"

3. Quel est son état ?

L'état est exited 

4. Quel est le nom de son image?  Avez-vous vu au point 1.1. d''où cette image provenait?

Le nom de l'image est "hello-world"  

5. Quelle commande le container a-t-il exécuté? 

Le container a exécuté la commande "/hello"

6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations 
dans l'interface graphique? 

Je ne vois pas mes containers dans docker desktop



### 1.3. Les images 

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? 

Je vois la liste de toutes les images téléchargées. Ces images servent de base pour créer des containers

2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.  

L'output est pratiquement la même, à la différence que je ne peux pas voir l'ID de l'image sur l'interface docker desktop

3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! 

La commande pour supprimer des images est : docker rm <image>

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? 

L'option "i" permet de garder STDIN ouvert et donc de recevoir des inputs. "t" permet d'avoir un pseudo terminal pour taper des commandes dans le container

2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? 

La commande exécutée est "bash"

3. Dans le container, quels sont les processus présents?  Et leurs PIDs? 

Les processus présents sont "bash" PID = 1 et "ps" PID = 9

4. Avec quel utilisateur êtes-vous loggé? 

L'utilisateur est root

5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 

Le container a accès à Internet, son résolveur est 213.186.33.99

### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 

L'adress ip du container est 172.17.0.4

2.  Votre container a-t'il des **ports** ouverts?  

Il n'a aucun port ouvert : 
docker inspect loving_villani | grep Port
            "PortBindings": {},
            "PublishAllPorts": false,
            "Ports": {},

### 2.3. Faire tourner un service dans un container


- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 

on peut voir qu'en faisant la commande "docker run --name=mon-serveur-web-2 nginx", le port occupé par le container est 80 alors qu'avec la commande "docker run -p8003:80 --name mon-serveur-web nginx", le port 80 du container correspond au port 8003 sur le vps.

<img width="1783" height="161" alt="image" src="https://github.com/user-attachments/assets/4779df38-85a3-4e89-8406-8556c6ad8eab" />


## 3. Construire des images

### 3.1. Figer un container 

<img width="1400" height="700" alt="image" src="https://github.com/user-attachments/assets/85a0e2c3-1a77-4880-bf5a-21234936fa54" />


### 3.2. Créer une image sur base d'un Dockerfile

<img width="1400" height="700" alt="image" src="https://github.com/user-attachments/assets/17de0cbd-e8f5-4074-a964-99ff3f9c93ba" />


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python