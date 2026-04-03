# # TP4 : Mise en place et sécurisation du DNS public


Noms des auteurs :  Hasanov Mustafa
Date de réalisation : 26/03/2026

# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

Pour pouvoir disposer d'un DNS public, il faut avant tout disposer d'un **nom de domaine**.  Nous utiliserons comme domaine parent le domaine **ephec-ti.be**, et chacun de votre groupe disposera de son propre sous-domaine, nommé selon le pattern suivant : ```l[1|2]-[#groupe].ephec-ti.be```. Par exemple, le groupe 2TL1-1 disposera du nom de domaine ```l1-1.ephec-ti.be```.     
## 1.1. Préparation

### Mise en place de l'environnement de travail.  

**Organisation du VPS**

Quelle sera votre hiérarchie de répertoires?  

```
  
  ├── server
  |    └── bind
  |          ├── Dockerfile
  |          ├── config
  |          ├── zones
  |          └── logs
  |
  ├── docker
  |
  └── backups
```


**Votre repository Github et son Wiki**

Quelle structure allez-vous donner au repository et au wiki ?  

```
  
  ├── server
  |    └── bind
  |          ├── Dockerfile
  |          ├── config
  |          ├── zones
  |          └── logs
  |
  ├── docker
  |
  └── backups

(https://github.com/EphecLLN/tps-admin-ii-2026-2tl1-4/tree/mustafa)
```


**Méthode de configuration**

Quelle procédure de gestion des configurations votre groupe a-t'il choisi ? 
### Nom de domaine 

```
l1-4.ephec-ti.be
```

## 1.2. Mise en place du serveur autoritaire

### 1.2.1 Premier test du container

Qu'observez-vous comme comportement pré-défini dans ce serveur Bind?  Indiquez vos observations et vos conclusions.  

`dig @localhost google.com #cette commande nous donne l'ip de google sans aucune erreur` 
-> `la récursion est autorisé (;; WARNING: recursion requested but not available si pas)`

### 1.2.2. Configuration du mode autoritaire 

- Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre? 

**Dans le fichier de config (named.conf):**

`Dans options{} : "recursion no; #cette ligne bloque la récursion"`

`"allow-query { any; }; #cette ligne permet a tout le monde de faire une requête au serveur"`

`Dans zone "nom de domaine" {} : "type master; #car serveur autoritaire" et "file "/var/cache/bind/<nom de domaine>.zone"; #c'est l'endroit ou bind sauvegardera" `

- Pourquoi interdit-on la récursion ? 

`On interdit la récursion pour éviter que n'importe qui puisse intéragir avec le serveur, ca permet que des pirates se servent du serveur`

- Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?  

`Configurer une zone inverse est utile que pour le propriétaire de l'ip (en gros le domaine)`

Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.  

```
options {
  directory "/var/cache/bind";
  // version statement for security to avoid hacking known weaknesses
  // if the real version number is revealed
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l1-4.ephec-ti.be." {
  type master;
  file "/var/cache/bind/l1-4.ephec-ti.be.zone";
  allow-transfer {
    none;
  };
  inline-signing yes;     #DNSSEC cree les cles
  dnssec-policy default;  #DNSSEC cree les cles
  dnssec-validation auto;  #Sert si le serveur devient resolveur
};
```

Faites le bilan de la validation : 
- Quelles commandes avez-vous utilisées?

`nslookup -type=soa l1-4.ephec-ti.be 127.0.0.1 #si cette commande fonctionne, le dns fonctionne`

- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?  

`Avec cette commande, nous avons obtenu le contenue de notre fichier de zone`

- Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 

`docker logs dns #cette commande nous montre les logs de notre server`

## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile. 

```
FROM internetsystemsconsortium/bind9:9.18

COPY config/named.conf /etc/bind/named.conf

COPY zones/l1-4.ephec-ti.be.zone /var/cache/bind/l1-4.ephec-ti.be.zone

RUN chown -R bind:bind /etc/bind/ && \
    chown bind:bind /var/cache/bind/l1-4.ephec-ti.be.zone

ENTRYPOINT ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
```

- Comment avez-vous validé votre image ? 

```
docker build -t serveur-dns-auth 
docker run -d --name=dns -p 53:53/udp -p 53:53/tcp serveur-dns-auth
docker ps # doit montrer que l'image est up
```


## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente

```
l1-4 IN NS ns.l1-4.ephec-ti.be.

ns.l1-4 IN A 91.134.137.237
```

- Montrez via des screenshots que la délégation fonctionne.  

## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster

<img width="1137" height="826" alt="image" src="https://github.com/user-attachments/assets/ac3d29b0-5967-4424-9401-cd9060423528" />

- Expliquez avec vos mots ce que signifie chaque test
```
Address: Valide si l'ip est correct

Connectivity: Verifie l'accès éxterieur

Consistency & Syntax: Pas de contradiction ni de faute dans les fichiers

DNSSEC: Vérifie si la sécurité du DNS fonctionne
```
- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

```

```

## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 
# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

- Documentez les modifications effectuées
- Après redémarrage de votre serveur, quels changements observez-vous? 
## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS
- Reproduisez ici votre record DS. 

## 2.3. Tester la sécurisation d'une zone DNS

 - Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés. 
## 2.4. Configurer un résolveur pour valider le DNSSEC

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  




