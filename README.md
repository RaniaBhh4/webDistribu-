# Architecture Web Distribuée – Microservices (Eureka & Actuator)

ESPRIT – Année universitaire 2026-2027

## Membres de l'équipe

- Rania Ben Hadj Hamida

## Microservices

| Microservice  | Technologie         | Port | Nom dans Eureka |
|---------------|---------------------|------|-----------------|
| Eureka Server | Spring Boot         | 8761 | –               |
| Candidat      | Spring Boot + H2    | 8081 | CANDIDAT        |
| Job           | Spring Boot + MySQL | 8082 | JOB             |
| Candidature   | Spring Boot + MySQL | 8085 | CANDITATURE     |
| Meeting       | Node.js / Express   | 8083 | MEETING         |
| Notification  | Python / FastAPI    | 8084 | NOTIFICATION    |
| **API Gateway** | Spring Cloud Gateway | **8080** | GATEWAY |

Code source : `backend/backend/microservices/`

## Atelier 1 – Eureka Server

- Serveur Eureka (`@EnableEurekaServer`) sur le port 8761.
- Candidat, Job et Candidature enregistrés comme clients Eureka.
- Meeting (`eureka-js-client`) et Notification (`py-eureka-client`) enregistrés dans le même serveur.
- Plusieurs instances : Candidat (8081, 8091), Meeting (8083, 8093), Notification (8084, 8094).

## Atelier 2 – Observabilité avec Spring Boot Actuator

- `spring-boot-starter-actuator` dans Candidat, Job et Candidature : endpoints `health`, `info`, `metrics`.
- `eureka.client.healthcheck.enabled=true` : Job passe **DOWN** dans Eureka quand MySQL est arrêté.
- Meeting et Notification : routes `GET /health` et `GET /info`, déclarées dans Eureka (`healthCheckUrl` / `statusPageUrl`).

## Atelier 6 – API Gateway

- Module `gateway` (port 8080, point d'entrée unique), enregistré dans Eureka.
- Routes statiques (`http://localhost:...`) et dynamiques (`lb://...`), en classe Java et en `application.properties` (un profil Spring par méthode).
- Load balancing : Round Robin par défaut ; Random appliqué uniquement à Candidat (`@LoadBalancerClient`).
- Portail Swagger unifié : http://localhost:8080/swagger-ui.html (Candidat + Job).
- Collection Postman : `documentation/atelier6/Atelier_API_Gateway.postman_collection.json`.
- Bonus : Circuit Breaker Resilience4j avec repli `/fallback/candidat`.

Rendu (réponses, logs, captures) : [documentation/atelier6](documentation/atelier6/README.md)

## Atelier 7 – OpenFeign

- Candidat appelle Job via un client Feign (`JobClient`).
- Endpoints : `/mic1/candidates/jobs`, `/mic1/candidates/jobs/{id}`, `/mic1/candidates/{id}/favorite-jobs`.

Rendu : [documentation/atelier7](documentation/atelier7/README.md)

## Captures

- Ateliers 1 et 2 (Eureka + Actuator) : **[Rendu.pdf](Rendu.pdf)**
- Atelier 6 (API Gateway) : **[documentation/atelier6](documentation/atelier6/README.md)**
- Atelier 7 (OpenFeign) : **[documentation/atelier7](documentation/atelier7/README.md)**

## Lancement

Ordre : MySQL → Eureka → Candidat / Job / Candidature → Meeting → Notification → Gateway.

```powershell
# Services Spring Boot (dans le dossier de chaque service)
mvn spring-boot:run

# Meeting
cd backend/backend/microservices/meeting; npm install; $env:PORT=8083; npm start

# Notification
cd backend/backend/microservices/notification
python -m venv venv; .\venv\Scripts\pip install -r requirements.txt
$env:PORT=8084; .\venv\Scripts\python -m app.main
```

Dashboard Eureka : http://localhost:8761
