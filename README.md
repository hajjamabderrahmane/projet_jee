# EventLink

EventLink est une application web de gestion des événements et des inscriptions. Elle permet aux utilisateurs de consulter les événements disponibles et de gérer leurs inscriptions. L'application dispose également d'un espace d'administration.

## Prérequis

Avant de lancer le projet, assurez-vous d'avoir installé :

- **Java 17** ou une version compatible.
- **MySQL 8** ou WAMP avec le serveur MySQL activé.
- **Node.js et npm**.
- Un navigateur web.

## Structure du projet

```text
projet_jee/
├── back-end/       # API REST Spring Boot
├── front-end/      # Interface React
├── database/       # Script de création de la base de données
└── README.md
```

## 1. Configuration de la base de données

1. Démarrer le serveur MySQL depuis WAMP ou votre installation MySQL.
2. Ouvrir phpMyAdmin à l'adresse `http://localhost/phpmyadmin`.
3. Importer le fichier `database/eventlink_db.sql`.

Ce script crée la base de données `eventlink_db`.

Vérifier ensuite la configuration dans :

`back-end/src/main/resources/application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/eventlink_db
spring.datasource.username=root
spring.datasource.password=
```

Adapter le nom d'utilisateur et le mot de passe selon votre configuration MySQL.

Les tables sont créées automatiquement au démarrage du backend grâce à Hibernate.

## 2. Installation et lancement du Backend

Ouvrir un terminal dans le dossier `back-end` :

```bash
cd back-end
```

Lancer l'application avec le Maven Wrapper :

**Windows :**
```bash
.\mvnw.cmd spring-boot:run
```

**Linux / macOS :**
```bash
./mvnw spring-boot:run
```

Le backend sera accessible à l'adresse :

`http://localhost:8080`

## 3. Installation et lancement du Frontend

Ouvrir un deuxième terminal dans le dossier `front-end` :

```bash
cd front-end
npm install
```

Configurer l'URL du backend dans un fichier `.env` à partir de `.env.example` :

```env
VITE_API_URL=http://localhost:8080
```

Lancer ensuite le frontend :

```bash
npm run dev
```

L'application sera accessible à l'adresse :

`http://localhost:5173`

## 4. Exécution de l'application

Pour utiliser l'application, les deux serveurs doivent être démarrés :

- Backend : `http://localhost:8080`
- Frontend : `http://localhost:5173`

Veillez également à ce que le serveur MySQL soit actif avant de démarrer le backend.