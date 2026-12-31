# C4 Model — Books Store System

An event-driven **Books Store System** modeled as architecture-as-code using the [C4 Model](https://c4model.com/) and [Structurizr DSL](https://structurizr.com/dsl) (`workspace.dsl`).

## Architecture Overview

### People & External Systems
- **Public User** — Browses published book details through the public API.
- **Authorized User** — Searches and administers book records via authenticated endpoints.
- **Authorization System** — External authentication and authorization provider.
- **Publisher System** — External source providing book metadata from multiple publishers.

### Containers (`Books Store System`)
- **Public Web API** — Serves public book details from PostgreSQL with Memcached read/write caching.
- **Admin Web API** (`Go`, `PostgreSQL`) — Handles administrative book operations (`Book Service`, `Authorization Service`, `Events Publisher Service`) and publishes domain events to Kafka.
- **Search Web API** (`Go`, `Elasticsearch`) — Provides authorized search over indexed book records.
- **Book Kafka System** (`Apache Kafka 3.0`) — Transports book-related domain events asynchronously.
- **Elasticsearch Events Consumer** (`Go`) — Consumes Kafka domain events and updates the search database.
- **Publisher Recurrent Updater** (`Kafka`) — Consumes external publisher updates and syncs them via the Admin Web API.
- **Database** (`PostgreSQL`), **Search Database** (`Elasticsearch`), **Reader Cache** (`Memcached`).

## Container Diagram

```mermaid
flowchart LR
    PublicUser["Public User"]
    AuthUser["Authorized User"]
    AuthSys["Authorization System (External)"]
    PubSys["Publisher System (External)"]

    subgraph BooksStore["Books Store System"]
        PublicAPI["Public Web API"]
        AdminAPI["Admin Web API (Go)"]
        SearchAPI["Search Web API (Go)"]
        PG[("Database (PostgreSQL)")]
        Cache[("Reader Cache (Memcached)")]
        Kafka["Book Kafka System (Kafka 3.0)"]
        ESConsumer["Elasticsearch Events Consumer (Go)"]
        ES[("Search Database (Elasticsearch)")]
        PubUpdater["Publisher Recurrent Updater (Kafka)"]
    end

    PublicUser --> PublicAPI
    PublicAPI --> PG
    PublicAPI --> Cache

    AuthUser --> BooksStore
    AuthSys -->|HTTPS| SearchAPI
    AuthSys -->|HTTPS| AdminAPI

    SearchAPI --> ES
    AdminAPI --> PG
    AdminAPI -->|Publishes events| Kafka

    ESConsumer --> Kafka
    ESConsumer --> ES

    PubUpdater --> PubSys
    PubUpdater --> AdminAPI
```

## Run Locally with Structurizr Lite

Preview and explore the interactive System Context, Container, and Component views defined in `workspace.dsl`:

```bash
docker pull structurizr/lite
docker run -it --rm -p 8080:8080 -v "$(pwd)":/usr/local/structurizr structurizr/lite
```

Then open `http://localhost:8080` in your browser.
