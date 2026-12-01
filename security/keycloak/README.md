# Camel Forage Keycloak Security Policy Example

This example demonstrates how to use Camel Forage to automatically configure a Keycloak security policy for route authorization with OIDC token validation.

## Prerequisites

1. **Forage plugin** installed:
   ```bash
   camel plugin add forage --gav=io.kaoto.forage:camel-jbang-plugin-forage:1.6.3
   ```

2. **Keycloak** running on `localhost:8180`:
   ```bash
   docker run -it --rm \
     -p 8180:8080 \
     -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
     -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin \
     quay.io/keycloak/keycloak:latest start-dev
   ```

3. **Keycloak realm and client** configured:
   - Create realm: `forage-demo`
   - Create client: `forage-app` (confidential, with client secret `change-me`, and **Direct access grants** enabled: the token request in [Testing](#testing) uses the password grant)
   - Create role: `user`
   - Create a test user `testuser` with an email, a first name and a last name, set its password to `testpassword` (not temporary), and assign the `user` role. Without those fields, or with a temporary password, Keycloak rejects the password grant with `Account is not fully set up`.

## Configuration

The `application.properties` file configures the Keycloak security policy:

- **Server URL**: `http://localhost:8180` - Keycloak server address
- **Realm**: `forage-demo` - Keycloak realm name
- **Client ID/Secret**: Credentials for the Keycloak client
- **Required Roles**: `user` - Roles required for access
- **Token Validation**: Issuer validation and public key auto-fetch enabled
- **Introspection**: Optional token introspection with caching

## What Happens

1. **Automatic Policy Creation**: Camel Forage creates a `KeycloakSecurityPolicy` bean from the configuration properties
2. **Public Endpoint**: `/api/public` is accessible without authentication
3. **Secure Endpoint**: `/api/secure` validates the Bearer token against Keycloak and checks role requirements
4. **Token Validation**: JWT tokens are validated using the Keycloak realm's public key

## Running the Example

### Using Camel JBang (Java DSL)

```bash
camel run Route.java application.properties
```

### Using Camel JBang (YAML DSL)

```bash
camel run route.camel.yaml application.properties
```

## Testing

### Public endpoint (no authentication needed)

```bash
curl http://localhost:8080/api/public
```

### Obtain a token from Keycloak

```bash
TOKEN=$(curl -s -X POST \
  http://localhost:8180/realms/forage-demo/protocol/openid-connect/token \
  -d "grant_type=password" \
  -d "client_id=forage-app" \
  -d "client_secret=change-me" \
  -d "username=testuser" \
  -d "password=testpassword" | jq -r '.access_token')
```

### Secure endpoint with valid token

```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/secure
```

### Secure endpoint without token (should fail)

```bash
curl http://localhost:8080/api/secure
```

## Export

Export the YAML route to Spring Boot or Quarkus:

```bash
# Spring Boot
camel export route.camel.yaml application.properties \
  --runtime=spring-boot \
  --gav=com.example:keycloak-security:1.0-SNAPSHOT \
  --directory=/tmp/keycloak-spring-boot

cd /tmp/keycloak-spring-boot && mvn spring-boot:run

# Quarkus
camel export route.camel.yaml application.properties \
  --runtime=quarkus \
  --gav=com.example:keycloak-security:1.0-SNAPSHOT \
  --directory=/tmp/keycloak-quarkus

cd /tmp/keycloak-quarkus && mvn clean compile quarkus:dev
```

The exported application listens on port 8080 and uses the Keycloak server on port 8180, so the commands in [Testing](#testing) work unchanged. Security policies on Spring Boot and Quarkus need Forage 1.6.3 or later.

## Features Demonstrated

- Automatic Keycloak security policy configuration via properties
- OIDC/JWT token validation against Keycloak server
- Role-based authorization on Camel routes
- Public vs. secured endpoint pattern
- Auto-fetch of Keycloak public key for token verification
- Optional token introspection with result caching

## Configuration Reference

| Property | Description | Default |
|----------|-------------|---------|
| `forage.keycloak.server.url` | Keycloak server URL | *(required)* |
| `forage.keycloak.realm` | Keycloak realm name | *(required)* |
| `forage.keycloak.client.id` | Client ID | *(required)* |
| `forage.keycloak.client.secret` | Client secret | *(required)* |
| `forage.keycloak.required.roles` | Comma-separated required roles | *(none)* |
| `forage.keycloak.all.roles.required` | All roles must be present | `false` |
| `forage.keycloak.required.permissions` | Comma-separated required permissions | *(none)* |
| `forage.keycloak.all.permissions.required` | All permissions must be present | `false` |
| `forage.keycloak.validate.issuer` | Validate token issuer | `true` |
| `forage.keycloak.auto.fetch.public.key` | Auto-fetch public key from Keycloak | `true` |
| `forage.keycloak.use.token.introspection` | Use token introspection endpoint | `false` |
| `forage.keycloak.introspection.cache.enabled` | Cache introspection results | `false` |
| `forage.keycloak.introspection.cache.ttl` | Introspection cache TTL (ms) | `300000` |
