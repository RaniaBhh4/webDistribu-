# Atelier 8 – Communication asynchrone avec RabbitMQ

Quand un Job est créé, le microservice **Job** (8082) publie un message texte dans la queue `jobQueue`. Le microservice **Candidat** (8081) consomme ce message et l'affiche dans sa console.

Code : [`backend/backend/microservices/job`](../../backend/backend/microservices/job) et [`backend/backend/microservices/candidat`](../../backend/backend/microservices/candidat)

- `pom.xml` (Job et Candidat) : `spring-boot-starter-amqp`
- `application.properties` (Job et Candidat) : `spring.rabbitmq.host/port/username/password`
- Candidat `config/RabbitMQConfig` : déclaration de la queue durable `jobQueue`
- Candidat `consumer/JobConsumer` : `@RabbitListener(queues = "jobQueue")`
- Job `producer/JobProducer` : `rabbitTemplate.convertAndSend("jobQueue", message)`
- Job `JobService.create()` : publie `Nouvelle offre disponible : <nom du Job>` après la sauvegarde

## Étape 1 – Installation de RabbitMQ

RabbitMQ 4.4.1 / Erlang 29.1.3, interface de gestion sur `http://localhost:15672` (guest / guest).

![](captures/rabbitmq-login.png)
![](captures/rabbitmq-overview.png)

## Étape 2 – Création d'un Job

Ordre de démarrage : RabbitMQ, Eureka, Candidat, Job.

`POST http://localhost:8082/api/jobs`

![](captures/postman-post-job-body.png)

Console Job :

![](captures/console-job.png)

## Étape 3 – Test de la communication asynchrone

Candidat arrêté, création d'un nouveau Job :

![](captures/postman-post-job-201.png)

Le message reste en attente dans `jobQueue` (Ready = 1) :

![](captures/queue-ready-1.png)

Après le redémarrage de Candidat, le message est consommé (Ready = 0) :

![](captures/queue-ready-0.png)

Console Candidat :

![](captures/console-candidat.png)
