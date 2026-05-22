# Rapport de résolution de bug 

- Nom du groupe : 2tl1-4
- Auteurs du rapport : HASANOV Mustafa, SCHENKEL Lucas, PETERS Arnaud
- Lien vers l'issue Github du bug considéré
https://github.com/EphecLLN/tps-admin-ii-2026-2tl1-10/issues/2
- Il n'y a pas eu d'usage de l'ia

## 1. Retour sur la reproduction du bug

*Décrivez brièvement comment s'est passé la reproduction du bug sur votre infrastructure.  Avez-vous facilement pu le constater? La procédure donnée par le groupe auteur du bug était-elle suffisante?* 

```
La reproduction du bug s'est passé sans problème, la procédure du groupe était claire.
```
## 2. Analyse du problème

*Dans cette section, vous listez systématiquement tous les symptômes collectés.  Pour chaque étape, vous donnez, brièvement mais précisément :* 
```
Outils 1:

while true; do curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080; sleep 1; done
```
<img width="1088" height="318" alt="image" src="https://github.com/user-attachments/assets/29f78648-c12d-4c4a-ae1b-0b9aaad2dd13" />
```
On observe ici qu'on reçoit toujours du trafic bien que le serveur soit arrêter.
```

```
Outils 2:

docker logs web2:
```
<img width="1091" height="434" alt="image" src="https://github.com/user-attachments/assets/7b34f823-901b-4bfb-aa8c-2f9119fdcca4" />
```
On observere qu'avant l'arrêt, le conteneur web2 fonctionnait parfaitement. On observe également que web2 ne renvoie plus rien lorsqu'il recoit des requêtes tandis que web1 renvoie bien des 'GET'
```

## 3. Explication du problème 

```
Le problème dans cette configuration était la ligne : server web1:80 max_fails=0;
Lorsqu'on ne met pas de "max_fails", nginx met cette valeur à 1 par défaut. Ce paramètre dit à nginx combien d'erreurs il doit recevoir avant d'arrêter d'interagir avec ce serveur. Lorsque ce paramètre est 0, cela signifie que le "max_fails" est désactivé, la conséquence est que nginx ne va jamais arrêter d'interagir avec le conteneur.
``` 

# 4. Correction du bug
```
Pour résoudre ce bug, il suffit juste de modifier la valeure du "max_fails" de la ligne "server web1:80 max_fails=0" dans le fichier nginx.conf à 1
```

# 5. Validation
```
Commande : docker stop web2; while true; do curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080; sleep 1;

Résultat attendu : 1 code 200 et 1 code et puis que des codes 200
Résultat obtenu : 1 code 200 et 1 code et puis que des codes 200
```
## Vérification
<img width="1085" height="164" alt="image" src="https://github.com/user-attachments/assets/787c01f9-68a7-4542-ab6c-5cea854119c3" />