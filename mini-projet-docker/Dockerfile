# Utiliser une image Java 17 légère pour exécuter le jar
FROM eclipse-temurin:17-jre-alpine

# Répertoire de travail dans le conteneur
WORKDIR /app

# Copier le fichier jar généré dans le conteneur
COPY target/paymybuddy.jar ./paymybuddy.jar

# Exposer le port sur lequel tourne l'application Spring Boot
EXPOSE 8080

# Commande pour lancer l'application
CMD ["java", "-jar", "paymybuddy.jar"]
