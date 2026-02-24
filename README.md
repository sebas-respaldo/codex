# Spring Boot + PostgreSQL + Docker + JPA

Proyecto base para empezar una aplicación Java en IntelliJ usando:

- Spring Boot 3
- Spring Data JPA
- PostgreSQL en Docker

## Requisitos

- Java 21
- Maven 3.9+
- Docker y Docker Compose
- IntelliJ IDEA

## Ejecutar PostgreSQL con Docker

```bash
docker compose up -d
```

La base queda con estos datos:

- DB: `demo`
- User: `demo`
- Password: `demo`
- Puerto: `5432`

## Ejecutar la app

```bash
./mvnw spring-boot:run
```

Si no tienes wrapper:

```bash
mvn spring-boot:run
```

## Endpoints de ejemplo

### Crear producto

```bash
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Teclado","price":45.99}'
```

### Listar productos

```bash
curl http://localhost:8080/api/products
```

## Abrir en IntelliJ

1. `File > Open` y selecciona la carpeta del proyecto.
2. IntelliJ detectará Maven automáticamente.
3. Configura el SDK en Java 21 si te lo pide.
4. Levanta PostgreSQL con `docker compose up -d`.
5. Ejecuta `DemoApplication` desde IntelliJ.

## Variables opcionales

Puedes sobrescribir credenciales con variables de entorno:

- `DB_HOST`
- `DB_PORT`
- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`
