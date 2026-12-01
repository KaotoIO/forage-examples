# Camel Forage Multi-Datasource Integration

This project demonstrates how to use Camel Forage to run Apache Camel routes that interact with multiple databases (MySQL and PostgreSQL).

## Prerequisites

- Docker (for running database containers)
- The PostgreSQL client `psql` and the MySQL client `mysql`, used by `setup-db.sh` (or run them in the database containers with `docker exec`, see below)
- Apache Camel CLI
- Maven (for Spring Boot export)
- **Forage plugin** installed:
  ```bash
  camel plugin add forage --gav=io.kaoto.forage:camel-jbang-plugin-forage:1.6.3
  ```

## Database Setup

### MySQL Database

Start a MySQL container:

```bash
docker run --rm --name camel-mysql -e MYSQL_ROOT_PASSWORD=pwd -p3306:3306 mysql:8.4
```

**Connection Details:**
- Host: `localhost`
- Port: `3306`
- User: `root`
- Password: `pwd`
- JDBC URL: `jdbc:mysql://localhost:3306`

### PostgreSQL Database

Start a PostgreSQL container using Camel infrastructure:

```bash
camel infra run postgres
```

**Connection Details:**
- Host: `localhost`
- Port: `5432`
- User: `test`
- Password: `test`
- JDBC URL: `jdbc:postgresql://localhost:5432/postgres`

### Create Test Data

Once both databases are running, create the schemas and sample data:

```bash
./setup-db.sh
```

This creates the MySQL `test.foo` table and the PostgreSQL `bar` table with sample rows.

`setup-db.sh` runs the `psql` and `mysql` clients on the host. If you don't have them, open each client in its database container (`camel infra run postgres` names its container `camel-postgres`) and paste the matching SQL statements from `setup-db.sh`:

```bash
docker exec -it camel-postgres psql -U test -d postgres
docker exec -it camel-mysql mysql -uroot -ppwd
```

## Running the Integration

```bash
camel run route.camel.yaml application.properties
```

Or run the same routes written in the Java DSL:

```bash
camel run Route.java application.properties
```

The forage plugin auto-discovers the required dependencies from the properties files, so no `--dep` flags are needed.

The integration creates two datasources (`ds1` and `ds2`) that can be referenced in Camel routes following Camel best practices.

### Export

Export the project to a Spring Boot or Quarkus application:

#### Spring Boot

```bash
camel export route.camel.yaml application.properties \
  --runtime=spring-boot \
  --gav=com.foo:acme:1.3-SNAPSHOT
```

```bash
mvn spring-boot:run
```

#### Quarkus

```bash
camel export route.camel.yaml application.properties \
  --runtime=quarkus
```

```bash
mvn clean compile quarkus:dev
```

## Features

- **Multiple Datasource Support**: Seamlessly work with MySQL and PostgreSQL databases
- **Spring Boot Integration**: Export to Spring Boot for production deployments
- **Monitoring**: When web and actuator dependencies are added, datasource and connection pool metrics are automatically exposed
- **Best Practices**: Follows Apache Camel conventions for datasource configuration and routing