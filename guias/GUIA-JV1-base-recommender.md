# Guía JV-1 · @IsaacRG5: proyecto base de nous-recommender

> **Issue:** [nous-recommender#3](https://github.com/nous-edu/nous-recommender/issues/3) (después [#4](https://github.com/nous-edu/nous-recommender/issues/4))
> **Responsable:** @IsaacRG5 (JV-1) · **Revisa:** @KevinGo24 (CS-2)
> **Rama:** `feature/3-scaffold-spring-boot-java`
> **Lee antes:** [03-arquitectura-hexagonal.md (sección nous-recommender)](../03-arquitectura-hexagonal.md), [api/contratos/README.md (formato del JWT)](../api/contratos/README.md)
> **Requisitos:** JDK 21 (Temurin), Docker (las pruebas levantan PostgreSQL con Testcontainers), `curl` y `unzip`

Todo lo de esta guía **ya fue probado**: `./mvnw verify` pasa las 5 pruebas (incluida la de arquitectura y una
que levanta PostgreSQL real), el servicio arranca, crea el esquema `recommender` y responde `401` a las rutas
protegidas sin token.

> **Versión:** Spring Initializr ya no ofrece Spring Boot 3. Usamos **Spring Boot 4.2.0** con Java 21.
> En Boot 4 los "starters" cambiaron de nombre (por ejemplo `spring-boot-starter-webmvc`), por eso conviene generar el proyecto con el comando de abajo.

## Qué cubre esta guía

| Criterio del issue #3 | Dónde |
|---|---|
| Web, Data JPA, Validation, Security, PostgreSQL, Flyway | Paso 1 |
| Paquetes `domain`, `application`, `adapter`, `config` | Paso 2 |
| Flyway con esquema `recommender` | Paso 3 |
| Validación del JWT de api-core | Paso 4 |
| Prueba ArchUnit de la regla de dependencias | Paso 5 |
| `/actuator/health`, Dockerfile y CI en verde | Pasos 3, 6 y 7 |

## Tus archivos

Todo el repo `nous-recommender` es tuyo. El único acuerdo con otros es el **formato del JWT** (con CS-1) y el
**JSON del test** (con ND-1), ambos en [api/contratos](../api/contratos/).

## Paso 0: rama

```bash
cd nous-recommender
git checkout develop && git pull
git checkout -b feature/3-scaffold-spring-boot-java
```

## Paso 1: generar el proyecto

`unzip -n` no reemplaza el README, el `.gitignore` ni nada de lo que ya tiene el repo:

```bash
curl -s https://start.spring.io/starter.zip \
  -d type=maven-project -d language=java -d bootVersion=4.2.0 -d javaVersion=21 \
  -d groupId=com.nous -d artifactId=recommender -d name=recommender -d packageName=com.nous.recommender \
  -d dependencies=web,data-jpa,validation,security,oauth2-resource-server,postgresql,flyway,actuator,testcontainers \
  -o /tmp/starter.zip
unzip -n /tmp/starter.zip -d .
rm -f HELP.md src/main/resources/application.properties
```

> En Windows sin `curl`: entra a https://start.spring.io, elige lo mismo (Maven, Java 21, Spring Boot 4.2.0, grupo `com.nous`,
> artefacto `recommender` y esas dependencias), descarga el zip y descomprímelo en el repo **sin reemplazar** archivos.

En `src/test/java/com/nous/recommender/TestcontainersConfiguration.java` cambia `postgres:latest` por `postgres:17` (la misma versión que Azure y nous-infra).

## Paso 2: paquetes de la arquitectura hexagonal

```bash
B=src/main/java/com/nous/recommender
mkdir -p $B/domain/{model,service} $B/application/port/{in,out} $B/application/service \
         $B/adapter/in/web $B/adapter/out/{persistence,coreapi} $B/config src/main/resources/db/migration
for d in $(find $B src/main/resources/db/migration -type d -empty); do touch $d/.gitkeep; done
```

Primera clase del dominio (Java puro, sin Spring ni JPA):

📄 `src/main/java/com/nous/recommender/domain/model/RiasecArea.java`
```java
package com.nous.recommender.domain.model;

/** Las 6 áreas del modelo vocacional de Holland (RIASEC). Java puro: sin Spring ni JPA. */
public enum RiasecArea {
    REALISTA('R'),
    INVESTIGADOR('I'),
    ARTISTICO('A'),
    SOCIAL('S'),
    EMPRENDEDOR('E'),
    CONVENCIONAL('C');

    private final char code;

    RiasecArea(char code) {
        this.code = code;
    }

    public char code() {
        return code;
    }

    public static RiasecArea fromCode(char code) {
        for (RiasecArea area : values()) {
            if (area.code == Character.toUpperCase(code)) {
                return area;
            }
        }
        throw new IllegalArgumentException("Área RIASEC desconocida: " + code);
    }
}
```

## Paso 3: configuración

📄 `src/main/resources/application.yml`
```yaml
server:
  port: ${PORT:8081}

spring:
  application:
    name: nous-recommender
  datasource:
    url: ${SPRING_DATASOURCE_URL:jdbc:postgresql://localhost:5433/nous?currentSchema=recommender}
    username: ${SPRING_DATASOURCE_USERNAME:nous}
    password: ${SPRING_DATASOURCE_PASSWORD:nous_local_123}
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate # las tablas las crea Flyway, nunca Hibernate
    properties:
      hibernate.default_schema: recommender
  flyway:
    schemas: recommender
    default-schema: recommender
    create-schemas: true

nous:
  jwt:
    # El mismo JWT_SECRET que usan api-core y notifications (ver nous-infra/.env.example)
    secret: ${JWT_SECRET:solo-para-desarrollo-local-cambia-esto-por-un-secreto-largo-de-64-caracteres}
    issuer: ${JWT_ISSUER:nous-api-core}
  core-api-url: ${CORE_API_URL:http://localhost:5080}
  web-url: ${WEB_URL:http://localhost:3000}

management:
  endpoints:
    web:
      exposure:
        include: health,info
```

Las tablas **solo las crea Flyway** (`ddl-auto: validate`). La primera migración (`V1__init.sql`) llega con el issue [#5](https://github.com/nous-edu/nous-recommender/issues/5).

## Paso 4: seguridad (JWT de api-core)

📄 `src/main/java/com/nous/recommender/config/SecurityConfig.java`
```java
package com.nous.recommender.config;

import java.nio.charset.StandardCharsets;
import java.util.List;
import javax.crypto.SecretKey;
import javax.crypto.spec.SecretKeySpec;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.oauth2.jose.jws.MacAlgorithm;
import org.springframework.security.oauth2.jwt.JwtDecoder;
import org.springframework.security.oauth2.jwt.JwtValidators;
import org.springframework.security.oauth2.jwt.NimbusJwtDecoder;
import org.springframework.security.oauth2.server.resource.authentication.JwtAuthenticationConverter;
import org.springframework.security.oauth2.server.resource.authentication.JwtGrantedAuthoritiesConverter;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;

/** Valida el JWT que emite nous-api-core (HS256, claim "role"). */
@Configuration
public class SecurityConfig {

    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http.csrf(csrf -> csrf.disable())
                .cors(Customizer.withDefaults())
                .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/actuator/health", "/actuator/health/**").permitAll()
                        .requestMatchers(HttpMethod.GET, "/api/test/questions").permitAll()
                        .anyRequest().authenticated())
                .oauth2ResourceServer(oauth -> oauth.jwt(jwt -> jwt.jwtAuthenticationConverter(rolesFromToken())));
        return http.build();
    }

    @Bean
    JwtDecoder jwtDecoder(@Value("${nous.jwt.secret}") String secret, @Value("${nous.jwt.issuer}") String issuer) {
        SecretKey key = new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), "HmacSHA256");
        NimbusJwtDecoder decoder = NimbusJwtDecoder.withSecretKey(key).macAlgorithm(MacAlgorithm.HS256).build();
        decoder.setJwtValidator(JwtValidators.createDefaultWithIssuer(issuer));
        return decoder;
    }

    /** El claim "role" (Student, University, Admin) se convierte en ROLE_Student, etc. */
    private JwtAuthenticationConverter rolesFromToken() {
        JwtGrantedAuthoritiesConverter roles = new JwtGrantedAuthoritiesConverter();
        roles.setAuthoritiesClaimName("role");
        roles.setAuthorityPrefix("ROLE_");
        JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(roles);
        return converter;
    }

    @Bean
    CorsConfigurationSource corsConfigurationSource(@Value("${nous.web-url}") String webUrl) {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of(webUrl));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "OPTIONS"));
        config.setAllowedHeaders(List.of("*"));
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);
        return source;
    }
}
```

## Paso 5: pruebas

Agrega ArchUnit en `pom.xml`, dentro de `<dependencies>`:

```xml
		<dependency>
			<groupId>com.tngtech.archunit</groupId>
			<artifactId>archunit-junit5</artifactId>
			<version>1.4.1</version>
			<scope>test</scope>
		</dependency>
```

📄 `src/test/java/com/nous/recommender/ArchitectureTest.java`
```java
package com.nous.recommender;

import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses;

import com.tngtech.archunit.core.importer.ImportOption;
import com.tngtech.archunit.junit.AnalyzeClasses;
import com.tngtech.archunit.junit.ArchTest;
import com.tngtech.archunit.lang.ArchRule;

/** Regla de dependencias: adapter -> application -> domain. Si alguien la rompe, el CI falla. */
@AnalyzeClasses(packages = "com.nous.recommender", importOptions = ImportOption.DoNotIncludeTests.class)
class ArchitectureTest {

    @ArchTest
    static final ArchRule el_dominio_es_java_puro = noClasses()
            .that().resideInAPackage("..domain..")
            .should().dependOnClassesThat()
            .resideInAnyPackage("org.springframework..", "jakarta.persistence..", "..application..", "..adapter..", "..config..")
            .allowEmptyShould(true);

    @ArchTest
    static final ArchRule la_aplicacion_no_conoce_los_adaptadores = noClasses()
            .that().resideInAPackage("..application..")
            .should().dependOnClassesThat()
            .resideInAnyPackage("..adapter..", "jakarta.persistence..", "org.springframework.web..")
            .allowEmptyShould(true);
}
```

📄 `src/test/java/com/nous/recommender/RiasecAreaTest.java`
```java
package com.nous.recommender;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

import com.nous.recommender.domain.model.RiasecArea;
import org.junit.jupiter.api.Test;

class RiasecAreaTest {

    @Test
    void convierte_la_letra_en_el_area() {
        assertEquals(RiasecArea.INVESTIGADOR, RiasecArea.fromCode('i'));
    }

    @Test
    void rechaza_letras_que_no_son_riasec() {
        assertThrows(IllegalArgumentException.class, () -> RiasecArea.fromCode('X'));
    }
}
```

## Paso 6: Dockerfile (para el entorno local)

📄 `Dockerfile`
```dockerfile
# Imagen para el entorno local (docker compose). En Azure se despliega el .jar con deploy.yml.
FROM eclipse-temurin:21-jdk AS build
WORKDIR /app
COPY .mvn .mvn
COPY mvnw pom.xml ./
RUN ./mvnw -B -q dependency:go-offline
COPY src src
RUN ./mvnw -B -q package -DskipTests

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

## Paso 7: probar y subir

```bash
./mvnw verify                      # con Docker abierto: "Tests run: 5, Failures: 0" y "BUILD SUCCESS"

# Levantar el servicio (PostgreSQL desde nous-infra: docker compose up -d postgres)
./mvnw spring-boot:run
curl localhost:8081/actuator/health          # {"status":"UP"...}
curl -i localhost:8081/api/test/attempts/me  # 401: está protegido
```

Los avisos `Could not transfer metadata ... flyway-community-db-support ... 401` de Maven son normales y no afectan.

```bash
git add -A
git commit -m "feat(recommender): proyecto base Spring Boot 4 con arquitectura hexagonal, Flyway y JWT (#3)"
git push -u origin feature/3-scaffold-spring-boot-java
gh pr create --base develop --title "feat(recommender): proyecto base Spring Boot" --body "Closes #3"
```

Pide la revisión a @KevinGo24 y avisa en el canal.

## Después de esta guía

| Siguiente | Qué |
|---|---|
| [#4](https://github.com/nous-edu/nous-recommender/issues/4) | ADR del test RIASEC en `nous-docs/adr/006-test-vocacional-riasec.md`. Acuerda con KevinGo24 el campo `riasecCodes` de cada carrera |
| [#5](https://github.com/nous-edu/nous-recommender/issues/5) | `V1__init.sql` y `V2__seed_questions.sql` con las tablas del esquema `recommender` |
| [#6](https://github.com/nous-edu/nous-recommender/issues/6) | Respuesta del test con el formato de [api/contratos/recommender-test-attempt.json](../api/contratos/recommender-test-attempt.json) |
