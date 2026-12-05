# Atelier 9 – Sécurisation de l'API Gateway avec Keycloak

La **Gateway** (8080) joue le rôle d'OAuth2 Resource Server : elle valide les tokens JWT émis par **Keycloak** (8089) avant d'autoriser l'accès aux microservices.

Code : [`backend/backend/microservices/gateway`](../../backend/backend/microservices/gateway)

- `pom.xml` : `spring-boot-starter-webflux`, `spring-boot-starter-oauth2-resource-server`, `spring-boot-starter-security`
- `config/SecurityConfig` : `/eureka/**` autorisé, toutes les autres routes authentifiées (JWT)
- `application.properties` : `spring.security.oauth2.resourceserver.jwt.issuer-uri=http://localhost:8089/realms/JobBoardKeycloack`

La Gateway garde le port **8080** (atelier 6) et la route Candidat est `/mic1/candidates`.

## Étape 1 – Keycloak

Keycloak 26.8.2 lancé avec `kc.bat start-dev --http-port=8089`.

![](captures/keycloak-demarrage.png)

Realm `JobBoardKeycloack` et client `gateway` (Client authentication, Service accounts roles, Root URL `http://localhost:8080`).

![](captures/keycloak-realm.png)

## Étape 2 – Accès sans token

`GET http://localhost:8080/mic1/candidates` -> **401 Unauthorized**

![](captures/postman-sans-token-401.png)

## Étape 3 – Génération du token

Postman, Authorization OAuth 2.0 :

- Grant type : Client Credentials
- Access Token URL : `http://localhost:8089/realms/JobBoardKeycloack/protocol/openid-connect/token`
- Client ID : `gateway`, Client Secret : onglet Credentials du client
- Client Authentication : Send as Basic Auth header

![](captures/postman-token-genere.png)

## Étape 4 – Accès avec token

`GET http://localhost:8080/mic1/candidates` -> **200 OK**

![](captures/postman-avec-token-200.png)
