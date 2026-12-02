## Spring WebFlux

A Spring WebFlux project based on reactive web application development, functional and annotation-based request handling.

### Overview

This repository contains a Spring WebFlux application demonstrating different approaches to building reactive web applications using the Spring ecosystem.

It includes both controller-based and functional request-handling components, along with service, repository, and entity layers.

### Topics Covered

- **Spring WebFlux:** Building reactive web applications using Spring WebFlux.
- **Reactive Request Handling:** Exploring reactive approaches like `Mono`, `Flux` to handling HTTP requests.
- **Annotation-Based Controllers:** Defining request handlers using controller classes.
- **Functional Endpoints:** Organizing request handling using `RouterFunctions`, `ServerResponse`, handler components.
- **Layered Architecture:** Separating application logic into controller, handler, service, repository, and entity layers.
- **Service Layer:** Implementing application business logic through service interfaces and implementations.
- **Repository Layer:** Organizing data access through repository components.
- **Application Configuration:** Configuring the application using `application.yml`.

### Getting Started

**Prerequisites:**
- Java JDK
- Maven
- An IDE such as IntelliJ IDEA or Eclipse

**Run the application:**

1. Clone the repository.
2. Import the `Webflux-Tut` project as a Maven project.
3. Configure the application settings in `src/main/resources/application.yml`.
4. Run `WebfluxTutApplication.java` from your IDE, or use Maven to build and run the application.

### Purpose

To explore Spring WebFlux and understand how reactive web applications can be structured using both annotation-based controllers and functional endpoints.