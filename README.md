<h1 align="center">
  <br>
  Karate CI/CD Base
  <br>
</h1>

<h4 align="center">Proyecto base de pruebas con Karate para Java, Gradle y GitHub Actions.</h4>

<p align="center">
  <a href="https://github.com/karatelabs/karate" target="_blank">Karate Test Automation</a> •
  <a href="https://gradle.org/" target="_blank">Gradle</a> •
  <a href="https://github.com/features/actions" target="_blank">GitHub Actions</a>
</p>

Este repositorio contiene ejemplos de automatización de APIs con Karate usando:
- Features de Karate para GET, POST y DELETE.
- Runners de prueba con Java y Gradle.
- Configuración de variables de entorno y parámetros en línea.
- Ejecución en paralelo y generación de reportes.
- Integración con GitHub Actions para CI/CD.

## Contenido del proyecto

- `src/test/java/users/runners/` – runners de pruebas para ejecutar suites de Karate.
- `src/test/resources/users/get/` – escenarios de consulta (GET).
- `src/test/resources/users/post/` – escenarios de creación (POST).
- `src/test/resources/users/delete/` – escenarios de eliminación (DELETE).
- `src/test/resources/users/json/` – datos de prueba.
- `src/test/resources/users/utils/` – utilidades de Java/JS compartidas.

## Instalación y ejecución

Requisitos:
- Java JDK instalado.
- Git instalado.
- Gradle wrapper disponible en el proyecto.

Desde la raíz del repositorio:

```bash
# Clonar el repositorio
git clone https://github.com/acorreapragma/calidad-software-ci-cd-with-karate-base.git
cd calidad-software-ci-cd-with-karate-base
```

### Ejecutar pruebas con Gradle

```bash
./gradlew test
```

### Ejecutar un runner específico

```bash
./gradlew test --tests users.runners.UserGetRunner -DbaseUrl=https://reqres.in
```

### Ejecutar una prueba concreta

```bash
./gradlew test -Dtest=UserGetRunner#userGet -DbaseUrl=https://reqres.in
```

## Uso de Karate

Karate permite escribir pruebas de API en formato Gherkin. Este proyecto incluye ejemplos de:
- Configuración con `karate-config.js`.
- Uso de variables y llamadas (`call`).
- Validaciones con `match`, expresiones regulares y comparaciones difusas.
- Ejecución de escenarios en paralelo.

## Consideraciones

- El proyecto usa el servicio demo `https://reqres.in` para algunas pruebas.
- El funcionamiento depende de la disponibilidad de ese servicio.
- Ajusta `baseUrl` según el entorno donde ejecutes las pruebas.

## Tecnologías

- Java
- Karate
- Gradle
- GitHub Actions

## Autores

- Andres F. Correa
- Mauro L. Ibarra P.
- Johan E. Agudelo

## Relacionados

- Karate: https://github.com/karatelabs/karate
- Gradle: https://gradle.org/

## Roadmap

- Agregar más escenarios de prueba.
- Integrar reportes avanzados.
- Añadir ejemplos de ejecución en pipelines de CI/CD.

