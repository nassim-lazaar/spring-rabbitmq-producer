# Spring Boot RabbitMQ Producer

Ce projet est un microservice Producteur (Producer) développé avec Spring Boot et RabbitMQ. Il permet de publier des messages JSON via une API REST.

## Technologies utilisées
- Java 17
- Spring Boot
- Spring AMQP (RabbitMQ)
- Lombok
- Jackson (Conversion JSON)

## Configuration
Le service s'exécute sur le port `8123` et se connecte à RabbitMQ sur `localhost:5672`.

Fichier `application.properties` :
```properties
spring.application.name=spring-rabbitmq-producer
server.port=8123
spring.rabbitmq.addresses=localhost:5672
```

## Utilisation
Envoyer une requête POST vers l'endpoint `/publish` :
- **URL** : `http://localhost:8123/publish`
- **Méthode** : POST
- **Body JSON** :
```json
{
  "message": "Test message RabbitMQ"
}
```
