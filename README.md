# wsb_jpa – JPA course starter project

Starter project for a university lab course on JPA and Hibernate (WSB, 2025): a Spring Boot application with an embedded H2 database and a small clinic domain made of patients, doctors, visits, medical treatments and addresses.

> This repository contains the starter code **as provided for the labs**. The lab tasks are described in [`wsb-jpa1/readme`](wsb-jpa1/readme) (in Polish) and are not solved here.

## What the starter includes

- **Entities**: `PatientEntity`, `DoctorEntity`, `VisitEntity`, `MedicalTreatmentEntity` and `AddressEntity`, plus the enums `Specialization` and `TreatmentType`. The relations between them are left for Lab 1.
- **A complete example slice for addresses**: a generic DAO on top of `EntityManager`, `AddressDao`, a service, a mapper and transfer object, a REST endpoint (`GET /address/{id}`) with a not-found handler, and three `@SpringBootTest` DAO tests.
- **H2 setup**: file database `~/test`, schema re-created on every start (`create-drop`), sample data from `data.sql`, SQL logging on.

## Lab tasks

| Lab | Topic |
|---|---|
| [Lab 1](wsb-jpa1/readme/Lab1.md) | Entity relationships (unidirectional and bidirectional), nullability, cascades and sample data |
| [Lab 2](wsb-jpa1/readme/Lab2.md) | Layered architecture for patients (DAO, service, mappers, TOs), `EntityManager` and service tests |
| [Lab 3](wsb-jpa1/readme/Lab3.md) | JPQL queries, `FetchMode.SELECT` vs `JOIN`, versioning and optimistic locking |

## Running it

Requires Java 17 and Maven.

```bash
cd wsb-jpa1
mvn spring-boot:run
```

The H2 console is then at http://localhost:8091/h2 (JDBC URL `jdbc:h2:file:~/test`, user `sa`, empty password).

## Tech stack

Spring Boot 3.4 · Spring Data JPA / Hibernate · H2 · Spring Web · Bean Validation · JUnit 5 · Maven
