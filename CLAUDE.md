# CLAUDE.md — data-jpa-event-consumer-spring-boot-starter

Spring Boot starter (part of the `spring-data-jpa-events` org). Annotate a local JPA entity with `@EventDriven(topic = "...")`, provide a `JpaRepository` for it, and the lib consumes CREATED/UPDATED/DELETED Kafka events and applies `save` / `deleteById`. Counterpart repo: `data-jpa-event-producer-spring-boot-starter` (`@EventProducer`). Event JSON shape: `{action, timestamp, entity}`.

## Modules (Gradle multi-project, root name `data-jpa-event-consumer`)
- `data-jpa-event-consumer` — core: `EntityEventToJpaHandler` (maps message → `EntityEvent`, CREATED/UPDATED → `repository.save`, DELETED → `deleteById(idExtractor(entity))`), `mapper/EntityEventMapper(+DefaultImpl)` (Jackson), `EntityEvent`, `EntityEventConsumerException`.
- `data-jpa-event-consumer-spring-boot-autoconfigure` — `@EventDriven` annotation, `DataJpaEventConsumerAutoconfiguration` (scans JPA metamodel, looks up repositories with `Repositories`, builds handlers; fails with `IllegalStateException` if no repository exists), `KafkaEntityEventConsumer` (single `@KafkaListener(id="entityEventConsumer", topics="#{@entityEventTopics}")` routing by topic).
- `data-jpa-event-consumer-spring-boot-starter` — empty aggregator (`api` of the two modules above).
- `data-jpa-event-consumer-spring-boot-sample-app` — sample + tests (`SampleApplicationIT`, test-side `EventProducer`/`RemoteUserEntity` simulate the remote service; Testcontainers Postgres + embedded Kafka).
- `buildSrc` — convention plugin `jpa-events.java-convention` (Java 17, Lombok, Spotless google-java-format 1.27.0, Spring Boot 3.5.12 BOM, GitHub Packages publishing, test filter `*Test|*IT|*CT`).

## Commands
- `./gradlew build` / `./gradlew test` (ITs need Docker).
- `./gradlew spotlessApply` before committing (ratchets from `origin/main`).
- Releases via `semantic-release` on `main`; use conventional commits. Version from git tags.

## Conventions & gotchas
- Package root: `com.github.spring.data.jpa.event.consumer[...]`.
- One handler per topic: `KafkaEntityEventConsumer` builds a `toMap` by topic, so two `@EventDriven` entities on the same topic would throw at startup.
- Unlike the producer repo, the convention plugin here has no jackson-bom override (Spring Boot 3.5.12 bump covers CVEs); the two `buildSrc` copies have drifted (Boot 3.5.11 vs 3.5.12) — keep them in sync when bumping.
- The publishing URL in the convention plugin still points at the *producer* repo's GitHub Packages (`.../data-jpa-event-producer-spring-boot-starter`); likely a copy-paste bug to fix before publishing this artifact.
- Kafka is the only transport. Keep the JSON contract compatible with the producer's `EntityEvent`.
- Don't create PRs/commit unless asked; develop on the assigned feature branch.
