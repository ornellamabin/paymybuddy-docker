Documentation du Projet PayMyBuddy - POC Docker
 1. Présentation du Projet

Nom du projet : PayMyBuddy - Docker Proof of Concept (POC)

Objectif : Ce projet a pour but de conteneuriser l'application PayMyBuddy à l'aide de Docker et Docker Compose. L'application permet aux utilisateurs de se connecter, de consulter leur solde, d'ajouter des connexions (amis) et d'effectuer des transferts d'argent entre eux.

Technologies utilisées :

 Java 17 (via Amazon Corretto)
 Spring Boot (backend)
 MySQL 8
 Docker & Docker Compose
 Maven



 2. Architecture du Projet

Description de l'architecture :

 Un conteneur `backend` (Spring Boot) expose le port 8080
 Un conteneur `mysql` expose le port 3306
 La base de données est initialisée automatiquement via `init.sql`
 Les deux services communiquent via un réseau Docker interne

Structure Docker Compose :

```yaml
paymybuddy-db:
    image: mysql:8.0.33
    platform: linux/amd64
    container_name: paymybuddy-db
    ports:
      - "3306:3306"
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "--password=rootpassword"]  # Use root for healthcheck
      interval: 10s
      timeout: 5s
      retries: 10
    environment:
      - MYSQL_DATABASE=db_paymybuddy
      - MYSQL_USER=user
      - MYSQL_PASSWORD=password
      - MYSQL_ROOT_PASSWORD=rootpassword
```

Fichiers clés :

 `Dockerfile`
`docker-compose.yml`
 `.env`
 `init.sql`
 `pom.xml`

---

3. Configuration Docker

 Dockerfile

```Dockerfile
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

```

 docker-compose.yml

Voir section précédente.

.env (exemple)

```
SPRING_DATASOURCE_URL=jdbc:mysql://db:3306/db_paymybuddy
SPRING_DATASOURCE_USERNAME=root
SPRING_DATASOURCE_PASSWORD=root
```

 init.sql

Contient :

 Création de la base et des tables
 Insertion des utilisateurs avec mot de passe chiffré
 Données pour les comptes bancaires, connexions et transactions

---

4. Compilation et Lancement

 Compilation

Si Maven n'est pas installé, utiliser Maven via l'extension VS Code ou un IDE Java.

Commande :

```bash
./mvnw clean install
```

> ⚠️ Problème rencontré : `mvn` non reconnu. Solution : installer Maven ou utiliser `mvnw`, sinon compiler avec l’IDE Java.

 Lancement des conteneurs

```bash
docker compose up --build
```

 Vérification des conteneurs

```bash
docker ps
```

---

5. Fonctionnalités Testées

 a) Connexion

 Email : `security@mail.com`
 Mot de passe : `123456`

Résultat : redirection vers la page d'accueil après login

 b) Transfert d'argent

 Sélection d'un buddy connecté
 Entrée d'un montant et description
 Soumission du transfert

Résultat : solde mis à jour, transaction enregistrée

 c) Historique des transactions

 Liste des transactions passées affichées par utilisateur

 d) Base de données pré-remplie

 5 utilisateurs présents dans la table `user`
 Connexions entre eux et historiques existants

---

 6. Problèmes Rencontrés et Solutions

 Problème 1 : Connexion échouée — "Email does not match any Buddy"

Cause : Les données en base n'étaient pas conformes (email mal inséré ou non reconnu)
Solution :

  Vérification du `init.sql`
  Utilisation d’`email` dans `UserDetailsService`
   Injection d’un utilisateur valide (ex: `security@mail.com`)

 Problème 2 : `mvn` non reconnu

Solution :

   Utiliser `mvnw` ou IDE Java
   Vérifier l’existence de `pom.xml` et fichiers Java valides

 Problème 3 : `mvnw` introuvable

Solution :

   Génération du fichier `mvnw` via `mvn -N io.takari:maven:wrapper`
   Ou copie du fichier `mvnw` et `mvnw.cmd` depuis un autre projet

 Problème 4 : Erreurs dans la classe `User`

Solution :

   Correction des annotations JPA (`@Column`, `@Entity`, etc.)
   Synchronisation avec la structure SQL

 Problème 5 : Projet sans `pom.xml`

Solution :

   Génération d’un projet Maven complet (avec structure et dépendances Spring Boot)
   Ajout manuel du `pom.xml`

---

 7. Captures d'écran (à insérer)

1. Docker Desktop : conteneurs en exécution
2. Page de connexion : formulaire login avec message d’erreur puis succès
3. Page d'accueil: après login
4. Page Transfert : formulaire de transfert
5. Historique des transactions
6. Structure du projet dans VS Code ou IntelliJ
7. Console compilation Maven
8. Docker Compose output

---

 8. Conclusion

Ce POC a permis de prouver que l'application PayMyBuddy pouvait être conteneurisée et exécutée de manière isolée avec Docker. Les fonctionnalités critiques telles que la connexion et le transfert d'argent ont été testées avec succès.

Prochaines étapes possibles :

 Ajout d'une interface utilisateur moderne (React ou Angular)
 Déploiement sur un cloud (Heroku, AWS, etc.)
 Intégration de tests automatisés CI/CD
 Sécurisation via Docker Secrets ou Vault

---

Réalisé par : SEHA-MABIN GRACE ORNELLA
