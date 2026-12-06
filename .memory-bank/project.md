# Project

Participants choose the project they want to build with this Spring Boot starter.

The repository is intended to demonstrate and exercise a workflow where
business-facing Cucumber specifications drive implementation tasks and vertical
feature delivery.

## Project Preferences

- Keep a durable context in `.memory-bank/`.
- Keep executable task plans in `.ai-tasks/`.
- Reserve `docs/` for future user-facing or project documentation.
- Prefer small, explicit changes.
- Prefer clear identifiers that connect specs, tasks, and implementation work.
- Maintain shared domain terms in `.memory-bank/ubiquitous-language.md`.
- Keep tests, classes, specs, routes, handlers, and user-facing copy aligned to
  the ubiquitous language.
- Prefer Java testing tools for verifying Java application behavior.
- Prefer Maven for compiling and running verification.
- Use the existing test suite before creating an extra verification test.
- Treat a delivery as complete only when it is test-complete for the implemented
  slice.
- When a feature includes browser-visible behavior that matters to the user,
  include browser-level UI verification through Page Objects in addition to
  lower-level tests.

## Application Framework

Spring MVC is the web stack for `full-application`. The blank module uses
`spring-boot-starter`. When implementing the first HTTP feature, replace it
with `spring-boot-starter-webmvc`, which includes embedded Tomcat.

## Toolchain

The project is currently run with:

- Java: `26-zulu`
- Maven: `4.0.0-rc-5`

Use:

```bash
sdk use java 26-zulu
sdk use maven 4.0.0-rc-5
mvn validate
```
