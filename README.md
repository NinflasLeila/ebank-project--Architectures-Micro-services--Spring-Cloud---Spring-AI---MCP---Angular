# Projet eBank : Microservices, Chatbot IA et Angular

**Étudiante :** Laila NINEFLAS
**Filière :** BDCC3
**Module :** Systèmes distribués, projet 1 : eBank

Application bancaire basée sur une **architecture microservices**, enrichie d'un **chatbot intelligent** (Spring AI + MCP) capable de choisir automatiquement le bon service pour répondre, et d'un **frontend Angular**.

---

## Sommaire

1. [Objectifs](#objectifs)
2. [Architecture globale](#architecture-globale)
3. [Technologies](#technologies)
4. [Partie 1 : Microservices](#partie-1--microservices)
5. [Partie 2 : Chatbot Spring AI et MCP](#partie-2--chatbot-spring-ai-et-mcp)
6. [Partie 3 : Frontend Angular](#partie-3--frontend-angular)
7. [Lancer le projet](#lancer-le-projet)
8. [Problèmes rencontrés et solutions](#problèmes-rencontrés-et-solutions)
9. [Pistes d'amélioration](#pistes-damélioration)

---

## Objectifs

- Concevoir deux microservices métier : **Customer Service** (clients) et **eBank Service** (comptes bancaires).
- Mettre en place l'infrastructure : **API Gateway**, **Discovery Service** (Eureka), communication **OpenFeign**, tolérance aux pannes avec **Resilience4j**.
- Créer un **chatbot** avec Spring AI qui comprend la question, choisit le ou les services nécessaires via **MCP**, récupère les données réelles et génère la réponse.
- Rendre le chatbot accessible depuis **Angular**, **Telegram** et **Discord**.

---

## Architecture globale

```text
                         ┌──────────────────┐
                         │     Angular      │
                         │     Frontend     │
                         └────────┬─────────┘
                                  │ HTTP
                                  ▼
                         ┌──────────────────┐
                         │   API Gateway    │  :9999
                         └────────┬─────────┘
                                  │
             ┌────────────────────┼────────────────────┐
             │                    │                    │
             ▼                    ▼                    ▼
      ┌─────────────┐      ┌─────────────┐     ┌──────────────┐
      │  Customer   │      │   eBank     │     │   eBank Bot  │
      │  Service    │◄────►│   Service   │     │  (Chatbot)   │
      │   :8056     │Feign │   :8057     │     │    :8088     │
      └──────┬──────┘      └──────┬──────┘     └───────┬──────┘
             │ MCP Server         │ MCP Server         │ MCP Client
             └────────────────────┴────────────────────┘
                          (Streamable HTTP, /mcp)

        ┌─────────────────────────────────────────────┐
        │ Discovery Service (Eureka) :8761            │
        │ Tous les services s'y enregistrent          │
        └─────────────────────────────────────────────┘

      ┌──────────────┐        ┌──────────────┐
      │   Telegram   │        │   Discord    │
      └──────┬───────┘        └──────┬───────┘
             │ Telegram API          │ Discord API
             └───────────┬───────────┘
                         ▼
                  eBank Bot (:8088)   <── sans passer par la Gateway
```

### Services

| Service | Port | Rôle |
|---|---|---|
| Customer Service | 8056 | Gestion des clients (CRUD) + outils MCP |
| eBank Service | 8057 | Gestion des comptes + outils MCP, appelle Customer Service via OpenFeign |
| Gateway Service | 9999 | Point d'entrée unique, routage dynamique via Eureka |
| Discovery Service | 8761 | Serveur Eureka (registre des services) |
| eBank Bot | 8088 | Chatbot IA (Spring AI, OpenAI, MCP, Telegram, Discord) |
| Frontend Angular | 4200 | Interface web (comptes + chatbot) |

### Flux du chatbot

```text
Question utilisateur
        │
        ▼
   eBank Bot  ──► LLM (OpenAI gpt-4o) analyse l'intention
        │
        ├──► client / info client ?  ──► outils MCP de Customer Service
        ├──► compte bancaire ?       ──► outils MCP de eBank Service
        └──► les deux ?              ──► appelle les deux
        │
        ▼
 Données réelles ──► LLM génère la réponse ──► Markdown / texte ──► utilisateur
```

---

## Technologies

| Domaine | Outils |
|---|---|
| Backend | Java, Spring Boot, Spring Data JPA, H2, Lombok |
| Microservices | Spring Cloud Gateway, Eureka, OpenFeign, Resilience4j |
| IA | Spring AI, OpenAI (gpt-4o), MCP (Streamable HTTP) |
| Clients du bot | Telegram (`telegrambots-spring-boot-starter`), Discord (`spring-boot-starter-discord`) |
| Frontend | Angular, Bootstrap, Bootstrap Icons, RxJS, ngx-markdown |
| Documentation API | Swagger / OpenAPI (springdoc) |

---

## Partie 1 : Microservices

### Customer Service

- Entité `Customer` (`id`, `name`, `email`), base H2 en mémoire.
- Architecture en couches : `entities`, `repositories`, `services`, `controllers`.
- Données de test insérées au démarrage avec un `CommandLineRunner` (5 clients).

| Méthode | Endpoint | Description |
|---|---|---|
| GET | `/customers` | Liste des clients |
| GET | `/customers/{id}` | Client par id |
| POST | `/customers` | Créer un client |

### eBank Service

- Entité `BankAccount` (`id`, `createdAt`, `balance`, `type`, `customerId`).
- Types de compte : `CURRENT_ACCOUNT` et `SAVING_ACCOUNT`.
- Champ `customer` en `@Transient` : non stocké en base, rempli à la volée via **OpenFeign** à partir de `customerId`.
- Règle d'intégrité : on ne peut pas créer un compte pour un client inexistant.

| Méthode | Endpoint | Description |
|---|---|---|
| GET | `/accounts` | Liste des comptes |
| GET | `/accounts/{id}` | Compte par id, avec les infos du client |
| POST | `/accounts` | Créer un compte |

### Infrastructure

- **Discovery Service** : serveur Eureka (`@EnableEurekaServer`), les autres services s'y enregistrent avec `eureka.client.enabled=true`.
- **API Gateway** : routage **statique** au début (`application.yml`), puis **dynamique** avec `DiscoveryClientRouteDefinitionLocator`. Les services sont alors appelés par leur nom : `/EBANK-SERVICE/accounts`, `/CUSTOMER-SERVICE/customers`.
- **OpenFeign** : client REST déclaratif `CustomerRestClient` (`@FeignClient(name = "customer-service")`, activé avec `@EnableFeignClients`).
- **Resilience4j** : `@CircuitBreaker` avec méthode de repli (fallback). Si Customer Service est arrêté, l'application ne plante pas et renvoie un client par défaut.

| Swagger Customer Service | Comptes via la Gateway |
|---|---|
| ![Swagger](images/img_9.png) | ![Gateway](images/img_24.png) |

| Registre Eureka | Compte enrichi via OpenFeign |
|---|---|
| ![Eureka](images/img_22.png) | ![Feign](images/img_26.png) |

**Tolérance aux pannes** : valeurs par défaut renvoyées quand Customer Service est arrêté.

![Fallback](images/img_27.png)

---

## Partie 2 : Chatbot Spring AI et MCP

Le microservice **`ebank-bot`** utilise un LLM pour comprendre la question et choisir les bons outils.

### Étapes de construction

1. **`ChatClient`** Spring AI avec OpenAI (endpoint `/chat`).
2. **Mémoire de conversation** avec `ChatMemory` et `MessageChatMemoryAdvisor` (les LLM sont *stateless* par défaut).
3. **`EbankAIAgent`** : l'agent IA, le contrôleur ne fait que le relais.
4. **Serveurs MCP** : dans Customer Service et eBank Service, les méthodes sont exposées avec `@McpTool` / `@McpToolParam`.
5. **Client MCP** dans `ebank-bot` : les outils sont chargés via `ToolCallbackProvider` et `defaultToolCallbacks(...)`.
6. **Prompt système** : le chatbot est limité au contexte bancaire (réponse « JE NE SAIS PAS » hors sujet).

### Outils MCP exposés

| Service | Outil | Description |
|---|---|---|
| Customer Service | `getAllCustomers` | Liste des clients |
| Customer Service | `findCustomerById` | Détails d'un client |
| Customer Service | `createCustomer` | Enregistrer un client |
| eBank Service | `getAllBankAccounts` | Liste des comptes |
| eBank Service | `getBankAccountById` | Détails d'un compte |
| eBank Service | `save` | Créer un compte (balance, type, customerId) |

### Configuration clé

```properties
# Serveurs MCP (customer-service et ebank-service)
spring.ai.mcp.server.protocol=streamable

# ebank-bot : LLM
spring.ai.openai.api-key=${OPENAI_API_KEY}
spring.ai.openai.chat.options.model=gpt-4o

# ebank-bot : connexions MCP (endpoint /mcp par défaut)
spring.ai.mcp.client.streamable-http.connections.customer.url=http://localhost:8056
spring.ai.mcp.client.streamable-http.connections.ebank.url=http://localhost:8057
```

### Endpoints du bot

| Méthode | Endpoint | Description |
|---|---|---|
| GET | `/chat?query=...` | Réponse complète en `text/plain` |
| GET | `/chat-streaming?query=...` | Réponse en streaming (`Flux<String>`) |

### Clients externes

- **Discord** : classe `DiscordBot` annotée `@DiscordController`, méthode `@DiscordMapping` appelée à chaque message. Les messages venant d'un bot sont ignorés. Il faut activer le *Message Content Intent* dans le portail développeur.
- **Telegram** : classe `TelegramBot` (`TelegramLongPollingBot`), token créé avec BotFather.

| Liste des clients | Ajout d'un compte |
|---|---|
| ![Clients](images/img_41.png) | ![Ajout](images/img_46.png) |

| Bot Discord | Bot Telegram |
|---|---|
| ![Discord](images/img_73.png) | ![Telegram](images/img_69.jpeg) |

---

## Partie 3 : Frontend Angular

### Fonctionnalités

- Projet Angular avec **Bootstrap** et **Bootstrap Icons**, barre de navigation avec `routerLink` (JavaScript Bootstrap chargé dans `angular.json`).
- **Composant Accounts** : tableau des comptes, état de la requête (`SUCCESS` / `ERROR`) avec `map` et `catchError`, affichage du message d'erreur.
- **CORS** configuré dans la Gateway (`globalcors`).
- **Intercepteur HTTP** + `LoadingService` (signal) : spinner affiché pendant les requêtes, centralisé pour toute l'application.
- **Composant BotUi** : champ de saisie (`ngModel`), appel du bot, rendu **Markdown** avec `ngx-markdown` (tableaux, listes).
- **Streaming** : `Flux<String>` côté Spring, `observe: 'events'` + `reportProgress: true` côté Angular, avec `partialText` pour afficher la réponse au fil de l'eau.

### Structure du frontend

```text
src/app/
├── accounts/        # composant Accounts
├── bot-ui/          # composant chatbot
├── model/           # account.model.ts (Account, RequestStatus, AccountListState)
├── services/        # LoadingService
├── interceptors/    # loadingInterceptor
├── app.routes.ts    # routes : accounts, bot
└── app.config.ts    # provideRouter, provideHttpClient, provideMarkdown
```

| Liste des comptes | Spinner de chargement |
|---|---|
| ![Comptes](images/img_64.png) | ![Spinner](images/img_67.png) |

**Chatbot en streaming avec tableau Markdown :**

![Streaming](images/img_89.png)

---

## Lancer le projet

**Prérequis :** Java 17+, Maven, Node.js, Angular CLI, clé d'API OpenAI.

**1. Variables d'environnement** (ne jamais écrire les secrets dans le code ni sur Git) :

```bash
export OPENAI_API_KEY=...
export TELEGRAM_BOT_TOKEN=...
export DISCORD_TOKEN=...
```

**2. Ordre de démarrage des services :**

1. `discovery-service` : http://localhost:8761
2. `customer-service` : http://localhost:8056
3. `ebank-service` : http://localhost:8057
4. `gateway-service` : http://localhost:9999
5. `ebank-bot` : http://localhost:8088

**3. Frontend :**

```bash
cd ebank-frontend
npm install
ng serve
```

Application disponible sur http://localhost:4200

### URLs utiles

| Ressource | URL |
|---|---|
| Eureka | http://localhost:8761 |
| Swagger Customer | http://localhost:8056/swagger-ui/index.html |
| Swagger eBank | http://localhost:8057/swagger-ui/index.html |
| Console H2 Customer | http://localhost:8056/h2-console |
| Comptes via Gateway | http://localhost:9999/EBANK-SERVICE/accounts |
| Clients via Gateway | http://localhost:9999/CUSTOMER-SERVICE/customers |
| Chatbot via Gateway | http://localhost:9999/EBANK-BOT/chat?query=liste des comptes |

### Exemples de questions pour le chatbot

- « Donne-moi la liste des clients »
- « Donne-moi les détails du client 2 »
- « Liste des comptes bancaires sous forme de tableau »
- « Ajoute un compte bancaire avec balance=3400 de type current account pour le client Siham »

---

## Problèmes rencontrés et solutions

| Problème | Solution |
|---|---|
| Le menu Bootstrap ne s'ouvre pas | Ajouter `bootstrap.bundle.js` dans la section `scripts` de `angular.json` |
| Erreur CORS entre Angular (4200) et Gateway (9999) | Configurer `globalcors` dans le `application.yml` de la Gateway |
| La Gateway ne route plus après le passage au dynamique | Utiliser le nom du service en majuscules dans l'URL (`/EBANK-SERVICE/...`) |
| Les LLM n'ont pas de mémoire | Ajouter `ChatMemory` avec `MessageChatMemoryAdvisor` |
| Le bot répond à des questions hors sujet | Ajouter un prompt système qui limite le champ d'activité |
| Réponse du bot affichée comme du HTML | `produces = MediaType.TEXT_PLAIN_VALUE` sur l'endpoint |
| Conflit Telegram / Eureka (Jersey) | `eureka.client.jersey.enabled=false` |
| Service Customer arrêté | Circuit breaker Resilience4j avec méthode de repli |

---

## Pistes d'amélioration

- Config Service pour la configuration centralisée
- Sécurité avec Keycloak
- Identifiant de conversation par utilisateur pour la mémoire du chatbot (actuellement `"user-1"` pour tous)
- DTO pour séparer les entités des réponses JSON
- Compteur de requêtes dans l'intercepteur de chargement (cas de requêtes en parallèle)
- Restreindre CORS à l'origine du frontend en production

---

**Réalisé par Laila NINEFLAS (BDCC3)**
