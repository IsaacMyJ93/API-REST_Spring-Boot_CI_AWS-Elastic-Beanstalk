# API REST Spring Boot — CI/CD y despliegue en AWS Elastic Beanstalk

Proyecto de aprendizaje y portfolio de Isaac Montero Jiménez centrado en el ciclo completo de una API backend Java: desarrollo con Spring Boot, integración continua con GitHub Actions y despliegue en producción en AWS Elastic Beanstalk.

> Estado actual: esqueleto del proyecto con pipeline de CI funcionando. La API REST con Spring Boot está en construcción; este README se irá actualizando conforme se añadan endpoints y tests.

## Qué demuestra este repo

- Proyecto Java 17 con Maven Wrapper, compilable sin Maven instalado.
- Integración continua con GitHub Actions: cada push y pull request a `main` compila el proyecto y ejecuta los tests con `./mvnw -B clean test` sobre JDK 17 (Temurin).
- Base preparada para el despliegue en AWS Elastic Beanstalk.

## Stack

- Java 17
- Maven (Wrapper incluido)
- GitHub Actions (CI)
- Spring Boot (en construcción)
- AWS Elastic Beanstalk (despliegue objetivo)

## Cómo ejecutarlo

Requisitos: JDK 17.

```bash
git clone https://github.com/IsaacMyJ93/API-REST_Spring-Boot_CI_AWS-Elastic-Beanstalk.git
cd API-REST_Spring-Boot_CI_AWS-Elastic-Beanstalk
./mvnw -B clean test
```

## Estructura

```text
.
├── .github/workflows/ci.yml   # Pipeline de CI: build y tests en cada push/PR a main
├── src/main/java/com/cicd/activity/
│   └── Main.java              # Punto de entrada actual
├── pom.xml                    # Proyecto Maven (Java 17)
└── mvnw / mvnw.cmd            # Maven Wrapper
```

## Roadmap

- [ ] Añadir Spring Boot y primer endpoint REST (`/health`).
- [ ] Tests unitarios con JUnit y Mockito.
- [ ] Empaquetado `.jar` y despliegue en AWS Elastic Beanstalk.
- [ ] CD automático desde GitHub Actions tras pasar CI.

## Autor

Isaac Montero Jiménez — desarrollador junior backend/full-stack (Java · Spring Boot · Python).
[LinkedIn](https://www.linkedin.com/in/isaac-montero-fintech) · [GitHub](https://github.com/IsaacMyJ93)
