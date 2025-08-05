# Microservices E-commerce

Un projet d'architecture microservices utilisant Spring Cloud pour une application e-commerce.

## Services

- **discovery-service** (8761) - Serveur Eureka pour la découverte de services
- **config-service** (9990) - Serveur de configuration centralisé
- **gateway-service** - Passerelle API
- **product-service** (8082) - Gestion des produits
- **user-service** - Gestion des utilisateurs
- **category-service** - Gestion des catégories
- **order-service** - Gestion des commandes

## Prérequis

- Java 21
- Maven 3.6+
- MySQL 8.0

## Configuration Base de Données

Créer une base de données MySQL :
```sql
CREATE DATABASE bd_product;
```

Configuration par défaut :
- Host: localhost:8889
- Username: root
- Password: root

## Démarrage

1. **Démarrer les services de base** (dans l'ordre) :
```bash
# Service de découverte
cd discovery-service
./mvnw spring-boot:run

# Service de configuration
cd ../config-service
./mvnw spring-boot:run
```

2. **Démarrer les autres services** :
```bash
# Service produit
cd ../product-service
./mvnw spring-boot:run

# Autres services...
cd ../user-service
./mvnw spring-boot:run
```

## Accès

- Eureka Dashboard: http://localhost:8761
- Config Server: http://localhost:9990
- Product Service: http://localhost:8082

## Technologies

- Spring Boot 3.4.5
- Spring Cloud 2024.0.1
- Java 21
- MySQL
- Lombok