
Noms des auteurs :  Hasanov Mustafa , Peeters Arnaud
Date de réalisation : 15/03/2026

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
  |     └── docker-compose.yml
  |
  └── backups
```

**Votre repository Github et son Wiki**

Quelle structure allez-vous donner au repository et au wiki ?  

repository : 

* Repository : Un dossier config pour le fichier named.conf, un dossier zones pour le fichier de zone, et le Dockerfile à la racine.

* Wiki : Documentation technique du déploiement, guide de mise à jour de la zone et publication du record DS.

**Méthode de configuration**

Quelle procédure de gestion des configurations votre groupe a-t'il choisi ? 
### Nom de domaine 

l1-4.ephec-ti.be

## 1.2. Mise en place du serveur autoritaire

### 1.2.1 Premier test du container

Qu'observez-vous comme comportement pré-défini dans ce serveur Bind?  Indiquez vos observations et vos conclusions. 
* Observations : Le serveur accepte les requêtes récursives (ex: résoudre https://www.google.com/search?q=google.com).
* Conclusions : Par défaut, l'image Bind est configurée comme un résolveur. Pour un usage public, il faut désactiver ce comportement pour éviter les attaques par amplification DNS et transformer le serveur en mode "autoritaire uniquement" 
### 1.2.2. Configuration du mode autoritaire 

- Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre? 
    * . Interdiction récursion : recursion no;

    * . Requêtes publiques : allow-query { any; };

    * . Maître de zone : type master; et file "/path/to/zone";
- Pourquoi interdit-on la récursion ? 

   Pour empêcher que notre serveur ne soit utilisé comme relais dans des attaques DDoS (Open Resolver).

- Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?  

   Non, car la gestion de la zone inverse (PTR) appartient au propriétaire de l'adresse IP publique


Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.  
```
 options {
  directory "/var/cache/bind";
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l1-4.ephec-ti.be." {
  type master;
  file "/etc/bind/zones/l1-4.ephec-ti.be.zone";
  allow-transfer { none; };
  inline-signing yes;
  dnssec-policy default;
};
```
```
$TTL 86400
@   IN  SOA ns.l1-4.ephec-ti.be. admin.l1-4.ephec-ti.be. (
        2026031601 ; Serial
        3600       ; Refresh
        1800       ; Retry
        604800     ; Expire
        86400 )    ; Minimum TTL

    IN  NS  ns.l1-4.ephec-ti.be.
ns  IN  A   91.134.137.237
www IN  A   91.134.137.237
```

Faites le bilan de la validation : 
- Quelles commandes avez-vous utilisées? 

   docker logs dns et dig @localhost www.l1-4.ephec-ti.be.

- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?  

  Le serveur renvoie un statut NOERROR avec l'IP 91.134.137.237. On observe également le flag aa

- Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 

  Utilisation de l'option -g dans le lancement de named

## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile. 
```
FROM internetsystemsconsortium/bind9:9.18
COPY config/named.conf /etc/bind/named.conf
COPY zones/ /etc/bind/zones/
RUN chown -R bind:bind /etc/bind/
ENTRYPOINT ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
```
- Comment avez-vous validé votre image ? 

  En vérifiant que le conteneur reste "Up" avec docker ps et en consultant les logs de démarrage.

## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente

  l1-4    IN    NS    ns.l1-4.ephec-ti.be.

  ns.l1-4 IN    A     91.134.137.237

- Montrez via des screenshots que la délégation fonctionne.  



## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster
<img width="1388" height="914" alt="Screenshot 2026-03-17 171922" src="https://github.com/user-attachments/assets/fee52352-d513-450e-9c8c-e02c43ef8c20" />

- Expliquez avec vos mots ce que signifie chaque test
   System & Basic : Nous avons confirmé que notre domaine répond bien quand on l'appelle.

   Address : Nous avons validé que notre IP (91.134.137.237) est correcte.

   Connectivity : Nous avons vérifié l'accès extérieur. L'alerte orange vient du fait que nous n'avons qu'un seul serveur (pas de secours) et pas d'IPv6.

   Consistency & Syntax : Nous avons vérifié qu'il n'y avait pas de fautes dans nos fichiers et que le serveur ne se contredisait pas.

   DNSSEC : Nous avons vérifié que notre verrou de sécurité est bien fermé.



- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

   Zone fonctionnelle. Amélioration possible : ajout d'un serveur DNS esclave pour la redondance.

## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 
# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

- Documentez les modifications effectuées

   Nous avons activé DNSSEC en ajoutant dnssec-policy default; et inline-signing yes; dans notre configuration. Bind a généré automatiquement nos clés (algorithme 13) et signe désormais chaque réponse

- Après redémarrage de votre serveur, quels changements observez-vous? 

   Le serveur ne se contente plus de donner une IP, il y ajoute une signature qui garantit l'origine et l'intégrité de l'information.

## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS

   Nous avons extrait notre clé DNSKEY pour calculer ce record DS, indispensable pour la zone parente :
l1-4.ephec-ti.be. IN DS 6733 13 2 62D425F4BB1217EE839A6B7649D3B3EC94E0EA639EBFB0C734ED5456CC8A1FFD

## 2.3. Tester la sécurisation d'une zone DNS

 - Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés. 

   Nous avons validé notre configuration avec dig +dnssec (qui affiche les signatures) et delv (qui nous confirme ; fully validated).

## 2.4. Configurer un résolveur pour valider le DNSSEC

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  

   Pour que notre résolveur vérifie les signatures, nous avons utilisé l'instruction dnssec-validation auto;.

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  




