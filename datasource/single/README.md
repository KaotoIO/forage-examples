# Camel Forage Database Integration

This guide demonstrates how to use Camel Forage to run Camel Routes that interact with a PostgreSQL database.

## Prerequisites

- Apache Camel with Forage support
- PostgreSQL database
- The PostgreSQL client `psql`, used by `setup-db.sh` (or Docker, to run it in the database container)
- Maven (for Spring Boot export)
- **Forage plugin** installed:
  ```bash
  camel plugin add forage --gav=io.kaoto.forage:camel-jbang-plugin-forage:1.6.3
  ```

## Quick Start

### 1. Start PostgreSQL Database

Launch PostgreSQL using Camel infrastructure:

```bash
camel infra run postgres
```

**Connection Details (defaults):**
- Host: `localhost` (override with `DB_HOST`)
- Port: `5432` (override with `DB_PORT`)
- Username: `test` (override with `DB_USER`)
- Password: `test` (override with `DB_PASSWORD`)
- JDBC URL: `jdbc:postgresql://localhost:5432/postgres`

### 2. Set Up Test Data

Create the sample table with test data:

```bash
./setup-db.sh
```

This creates the `bar` table and inserts sample rows.

`setup-db.sh` runs the PostgreSQL client `psql` on the host. If you don't have it, open `psql` in the container that `camel infra run postgres` started (it's named `camel-postgres`) and paste the SQL statements from `setup-db.sh`:

```bash
docker exec -it camel-postgres psql -U test -d postgres
```

### 3. Run the Integration

```bash
camel run route.camel.yaml application.properties
```

Or run the same routes written in the Java DSL:

```bash
camel run Route.java application.properties
```

The forage plugin auto-discovers the required dependencies from the properties files, so no `--dep` flags are needed.

## DataSource Configuration

The integration automatically creates a single datasource named `dataSource` following Camel's naming conventions. This datasource is immediately available for use with Camel components, particularly the `sql` component, without additional configuration.

## Export

### Spring Boot

```bash
camel export route.camel.yaml application.properties \
  --runtime=spring-boot \
  --gav=com.foo:acme:1.6-SNAPSHOT
```

```bash
mvn spring-boot:run
```

### Quarkus

```bash
camel export route.camel.yaml application.properties \
  --runtime=quarkus
```

```bash
mvn clean compile quarkus:dev
```

## Features

- **Single DataSource**: Simplified configuration with one primary database connection
- **Convention over Configuration**: Uses Camel's standard naming conventions
- **Spring Boot Ready**: Easy export to Spring Boot with built-in monitoring
- **Production Ready**: Includes connection pooling and metrics when using actuators
