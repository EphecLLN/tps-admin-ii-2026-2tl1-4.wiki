## TP9 : Micro services et Message Broker

**Noms des auteurs :** Lucas Schenkel 

**Date de réalisation :** 28/05/2026 

---

# 1 Micro services

L'architecture du dossier api permettant la mise en place de micro services est celle-ci : 
```
api/
├── Dockerfile
├── main.py
├── woody.py
├── requirements.txt
│
├── misc/
│   ├── Dockerfile
│   ├── main.py
│   ├── woody.py
│   └── requirements.txt
│
├── products/
│   ├── Dockerfile
│   ├── main.py
│   ├── woody.py
│   └── requirements.txt
│
└── orders/
    ├── Dockerfile
    ├── main.py
    ├── woody.py
    └── requirements.txt
```

J'ai repris le fichier main.py dans chaque sous dossier et j'ai gardé uniquement la partie qui concernait le sous-dossier en question. Je n'ai pas modifié les autres fichiers.

J'ai aussi modifié le fichier docker-compose.yml pour y mettre les nouveaux containers api : 

```
version: "3.9"

services:

  db:
    image: lucasschnkl/woody_database:latest
    cap_add:
      - SYS_NICE
    restart: always
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    ports:
      - "3306:3306"

  redis:
    image: redis:7-alpine
    deploy:
      replicas: 1

  misc-api:
    image: lucasschnkl/woody_api_misc:latest
    restart: always
    depends_on:
      - redis
    deploy:
      replicas: 2
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/api/misc/time"]
      interval: 30s
      timeout: 10s
      retries: 3

  products-api:
    image: lucasschnkl/woody_api_products:latest
    restart: always
    depends_on:
      - db
      - redis
    deploy:
      replicas: 2

  orders-api:
    image: lucasschnkl/woody_api_orders:latest
    restart: always
    depends_on:
      - db
    deploy:
      replicas: 2

  front:
    image: lucasschnkl/woody_front:latest

  reverse:
    image: lucasschnkl/woody_rp:latest
    ports:
      - "8081:8080"
    depends_on:
      - front
      - misc-api
      - products-api
      - orders-api
```

Pour ce qui est de la configuration de nginx, j'ai ceci : 

```
server {
    listen 8080;

    # --- CORS ---
    add_header Access-Control-Allow-Origin * always;
    add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS" always;
    add_header Access-Control-Allow-Headers "Content-Type, Authorization, HX-Request" always;

    # --- OPTIONS PRE-FLIGHT ---
    location / {

        if ($request_method = OPTIONS) {
            return 204;
        }

        proxy_pass http://front:80;
    }

    # --- MISC SERVICE ---
    location = /api/misc {
        proxy_pass http://misc-api:5000;
    }

    location /api/misc/ {

        if ($request_method = OPTIONS) {
            return 204;
        }

        proxy_pass http://misc-api:5000;
    }

    # --- PRODUCT SERVICE ---
    location = /api/products {
        proxy_pass http://products-api:5000;
    }

    location /api/products/ {

        if ($request_method = OPTIONS) {
            return 204;
        }

        proxy_pass http://products-api:5000;
    }

    # --- ORDER SERVICE ---
    location = /api/orders {
        proxy_pass http://orders-api:5000;
    }

    location /api/orders/ {

        if ($request_method = OPTIONS) {
            return 204;
        }

        proxy_pass http://orders-api:5000;
    }
}
```

J'ai ensuite mis à jour ma stack avec la commande ```docker stack deploy -c docker-compose.yml woody_lucas``` 

# 2 Communication Asynchrone

J'ai rajouté au docker-compose.yml le container rabbitmq comme ceci : 

```
  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "15672:15672"
    deploy:
      replicas: 1
```

Ensuite j'ai rajouté dans le fichier main.py du container 'orders-api' une fonction permettant d'envoyer à la file d'attente les commandes et j'ai modifié la fonction 'create_order' afin qu'elle remplisse cette file d'attente : 

```
@app.route('/api/orders/do', methods=['GET'])
def create_order():
    send_to_queue(request.values)

    return "status: queued"
```

Suite à ça, on peut apercevoir qu'on reçoit une réponse instantanément après avoir appuyé sur le bouton 'Order products' 

# API Gateway

Voici le nouveau fichier contenant le limitation de requêtes : 

```
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;

server {
    listen 8080;

    limit_req zone=api_limit burst=20 nodelay;

    add_header Access-Control-Allow-Origin * always;
    add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS" always;
    add_header Access-Control-Allow-Headers "Content-Type, Authorization, HX-Request" always;

    location / {

        if ($request_method = OPTIONS) {
            return 204;
        }

        proxy_pass http://front:80;
    }

    location = /api/misc {
        proxy_pass http://misc-api:5000;
    }

    location /api/misc/ {

        limit_req zone=api_limit burst=20 nodelay;

        if ($request_method = OPTIONS) {
            return 204;
        }

        proxy_pass http://misc-api:5000;
    }

    location = /api/products {
        proxy_pass http://products-api:5000;
    }

    location /api/products/ {

        limit_req zone=api_limit burst=20 nodelay;

        if ($request_method = OPTIONS) {
            return 204;
        }

        proxy_pass http://products-api:5000;
    }

    location = /api/orders {
        proxy_pass http://orders-api:5000;
    }

    location /api/orders/ {

        limit_req zone=api_limit burst=20 nodelay;

        if ($request_method = OPTIONS) {
            return 204;
        }

        proxy_pass http://orders-api:5000;
    }
}
```

Et voici la preuve que la limitation fonctionne :
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f37840ce-c8af-4a9d-9cbd-54065e2baea9" />
