# API Gateway

Point d'entrée unique des microservices : Spring Cloud Gateway, avec Spring Boot 3.3.13 et Spring Cloud 2023.0.6.

- Port : **8080**
- Nom dans Eureka : **GATEWAY**

Rendu de l'atelier (réponses, logs, captures, collection Postman) : [documentation/atelier6](../../../../documentation/atelier6/README.md)

## Profils

| Profil | Routes |
|---|---|
| `statique-java` | `config/StaticRoutesConfig.java` → `http://localhost:8081` / `:8082` |
| `statique-props` | `application-statique-props.properties` → `http://localhost:8081` / `:8082` |
| `dynamique-java` | `config/DynamicRoutesConfig.java` → `lb://candidat`, `lb://job` |
| `dynamique` (par défaut) | `application-dynamique.properties` → `lb://` vers les 5 services + documentation OpenAPI |
| `dynamique,bonus` | Idem, avec un Circuit Breaker sur Candidat (`/fallback/candidat`) |

## Routes (profil `dynamique`)

| Path | Service |
|---|---|
| `/mic1/**` | candidat |
| `/api/jobs/**`, `/api/categories/**` | job |
| `/mic3/**` | canditature |
| `/api/meetings/**` | meeting |
| `/api/notifications/**` | notification |
| `/candidat/v3/api-docs`, `/job/v3/api-docs` | documentation OpenAPI (`RewritePath`) |

## Load balancing

- `LoadBalancerConfig` : `@LoadBalancerClient(name = "candidat")` applique la stratégie Random (`CandidatLoadBalancerConfig`) au seul service `candidat`. Les autres services restent en Round Robin (stratégie par défaut).
- Pour observer le comportement par défaut, mettre `@LoadBalancerClient` en commentaire.
- Les logs DEBUG (`org.springframework.cloud.gateway`, `reactor.netty.http.client`) affichent la route et l'instance contactée.

## URLs utiles

- Swagger unifié : http://localhost:8080/swagger-ui.html
- Routes actives : http://localhost:8080/actuator/gateway/routes
- Circuit breakers : http://localhost:8080/actuator/circuitbreakers

## Lancement

```powershell
mvn spring-boot:run
mvn spring-boot:run "-Dspring-boot.run.profiles=statique-java"
```
