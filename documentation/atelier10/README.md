# Atelier 10 – Sécurisation d'un microservice avec Keycloak

Le microservice **Candidat** (8081) devient un OAuth2 Resource Server : il valide lui-même les tokens JWT émis par **Keycloak** (8089).

Code : [`backend/backend/microservices/candidat`](../../backend/backend/microservices/candidat)

- `pom.xml` : `spring-boot-starter-security`, `spring-boot-starter-oauth2-resource-server`, `spring-security-oauth2-jose`
- `config/SecurityConfig` : `@EnableMethodSecurity`, `/actuator/**` autorisé, toutes les autres requêtes authentifiées (JWT)
- `application.properties` : `issuer-uri` et `jwk-set-uri` du realm `JobBoardKeycloack`

Les endpoints suivent le path existant du contrôleur : `/mic1/candidates` au lieu de `/candidats`.

## Étape 1 – Configuration Keycloak

Realm `JobBoardKeycloack` :

- Client `candidat-service` : Client authentication, Standard flow, Direct access grants, Service accounts roles
- Rôles du client : `admin`, `user`
- Utilisateurs : `ahmed` (admin) et `amine` (user), mot de passe non temporaire

![](captures/keycloak-users.png)

## Étape 2 – Accès sans token

`GET http://localhost:8081/mic1/candidates` -> **401 Unauthorized**

![](captures/postman-sans-token-401.png)

## Étape 3 – Accès avec token

Postman, Authorization OAuth 2.0 :

- Grant type : Password Credentials
- Access Token URL : `http://localhost:8089/realms/JobBoardKeycloack/protocol/openid-connect/token`
- Client ID : `candidat-service`, Client Secret : onglet Credentials du client
- Username / Password : `ahmed`
- Scope : `openid`

`GET http://localhost:8081/mic1/candidates` -> **200 OK**

![](captures/postman-avec-token-200.png)
