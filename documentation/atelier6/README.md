# Atelier 6 – API Gateway

Code : [`backend/backend/microservices/gateway`](../../backend/backend/microservices/gateway)

- Gateway sur le port **8080** (8085 est déjà pris par Candidature).
- Candidat : `/mic1/**` (8081, 8091). Job : `/api/jobs/**`, `/api/categories/**` (8082).
- Un profil par méthode : `statique-java`, `statique-props`, `dynamique-java`, `dynamique` (par défaut), `bonus`.

## Partie 1 – Création du projet

Dépendances `spring-cloud-starter-gateway` et `spring-cloud-starter-netflix-eureka-client`, annotation `@EnableDiscoveryClient`.

![Eureka](captures/p1-p3-eureka-instances.png)

## Partie 2 – Configuration statique

Méthode 1 : `StaticRoutesConfig.java`

![](captures/p2-m1-routes-statique-java.png)
![](captures/p2-m1-get-jobs-via-gateway.png)

Méthode 2 : `application-statique-props.properties`

![](captures/p2-m2-routes-statique-props.png)
![](captures/p2-m2-get-candidats-via-gateway.png)

## Partie 3 – Configuration dynamique

Méthode 1 : `DynamicRoutesConfig.java` (`lb://candidat`, `lb://job`)

![](captures/p3-m1-routes-dynamique-java.png)
![](captures/p3-m1-get-candidats-via-gateway.png)

Méthode 2 : `application-dynamique.properties`

![](captures/p3-m2-routes-dynamique-props.png)

### Question 2.b

8 requêtes `GET /mic1/candidates` avec 2 instances de Candidat :

```
R:/192.168.1.134:8091
R:/192.168.1.134:8081
R:/192.168.1.134:8091
R:/192.168.1.134:8081
R:/192.168.1.134:8091
R:/192.168.1.134:8081
R:/192.168.1.134:8091
R:/192.168.1.134:8081
```

Les instances alternent : l'algorithme par défaut est **Round Robin**. Logs : [q2b-round-robin.txt](extraits-logs/q2b-round-robin.txt)

### Question 3

Autres algorithmes :
- Spring Cloud LoadBalancer : Round Robin, Random, Weighted, Zone Preference, Same Instance Preference, Sticky Session, Health Check.
- Hérités de Ribbon : Weighted Response Time, Zone Avoidance, Best Available, Availability Filtering, Retry.

Random appliqué uniquement à Candidat : `LoadBalancerConfig.java` (`@LoadBalancerClient(name = "candidat", ...)`) et `CandidatLoadBalancerConfig.java` (`RandomLoadBalancer`).

12 requêtes `GET /mic1/candidates` :

```
8091, 8091, 8081, 8081, 8091, 8081, 8081, 8081, 8091, 8091, 8081, 8091
```

Plus d'alternance régulière, la même instance peut revenir plusieurs fois de suite : c'est **Random**. Logs : [q3-random.txt](extraits-logs/q3-random.txt)

## Partie 4 – Documentation et tests

Swagger de chaque microservice :

![](captures/p4-swagger-candidat-8081.png)
![](captures/p4-swagger-job-8082.png)

Portail unifié : http://localhost:8080/swagger-ui.html

![](captures/p4-swagger-unifie-candidat.png)
![](captures/p4-swagger-unifie-job.png)

Collection Postman : [Atelier_API_Gateway.postman_collection.json](Atelier_API_Gateway.postman_collection.json)

Candidat et Job : tous les tests passent. Candidature, Meeting et Notification n'étaient pas lancés, d'où les 503.

![](captures/p4-postman-run-1.png)
![](captures/p4-postman-run-2.png)
![](captures/p4-postman-run-3.png)
![](captures/p4-postman-run-4.png)

## Bonus – Circuit Breaker

Profil `bonus` : filtre `CircuitBreaker` sur la route Candidat, avec un repli vers `/fallback/candidat`.
