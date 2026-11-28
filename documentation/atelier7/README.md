# Atelier 7 – Communication entre microservices avec OpenFeign

Le microservice **Candidat** (8081) appelle le microservice **Job** (8082) de manière synchrone avec OpenFeign.

Code : [`backend/backend/microservices/candidat`](../../backend/backend/microservices/candidat)

- `pom.xml` : `spring-cloud-starter-openfeign`
- `CandidatApplication` : `@EnableFeignClients`
- `dto/JobDTO` : id, name, available
- `client/JobClient` : `@FeignClient(name = "job-service", url = "http://localhost:8082")`
- `CandidateService` / `CandidateController` : appels vers Job et favoris
- `Candidate` : `@ElementCollection Set<Long> favoriteJobs`

Les endpoints suivent le path existant du contrôleur : `/mic1/candidates` au lieu de `/api/candidates`.

![Swagger Candidat](captures/swagger-candidat.png)

## Scénario 1 – Liste des jobs et job par id

`GET http://localhost:8081/mic1/candidates/jobs`

![](captures/s1-get-jobs.png)

`GET http://localhost:8081/mic1/candidates/jobs/1`

![](captures/s1-get-job-1.png)

## Scénario 2 – Jobs favoris

```
POST http://localhost:8081/mic1/candidates/1/favorite-jobs/1    -> 200  Job saved as favorite successfully.
POST http://localhost:8081/mic1/candidates/1/favorite-jobs/2    -> 200  Job saved as favorite successfully.
POST http://localhost:8081/mic1/candidates/1/favorite-jobs/999  -> 404  Job not found with ID: 999
```

`GET http://localhost:8081/mic1/candidates/1/favorite-jobs`

![](captures/s2-get-favorite-jobs.png)
