# Spring Boot Maven Project

This is a basic Spring Boot project set up with Maven.

## Build the project

```
mvn clean install
```

## Run the project

```
mvn spring-boot:run
```

The application will start on http://localhost:8080/

## Project Structure
- `src/main/java/com/example/demo` - Java source code
- `src/main/resources` - Application resources
- `src/test/java/com/example/demo` - Test source code
- `pom.xml` - Maven configuration

## REST Endpoint
- `GET /` returns `Hello, Spring Boot!`
