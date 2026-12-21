# CLAUDE.md — data-jpa-event-consumer-spring-boot-starter

Spring Boot starter (part of the `spring-data-jpa-events` org). Annotate a local JPA entity with `@EventDriven(topic = "...")`, provide a `JpaRepository` for it, and the lib consumes CREATED/UPDATED/DELETED Kafka events and applies `save` / `deleteById`. Counterpart repo: `data-jpa-event-producer-spring-boot-starter` (`@EventProducer`). Event JSON shape: `{action, timestamp, entity}`.

## Modules (Gradle multi-project, root name `data-jpa-event-consumer`)
- `data-jpa-event-consumer` — core: `EntityEventToJpaHandler` (maps message → `EntityEvent`, CREATED/UPDATED → `repository.save`, DELETED → `deleteById(idExtractor(entity))`), `mapper/EntityEventMapper(+DefaultImpl)` (Jackson), `EntityEvent`, `EntityEventConsumerException`.
- `data-jpa-event-consumer-spring-boot-autoconfigure` — `@EventDriven` annotation, `DataJpaEventConsumerAutoconfiguration` (scans JPA metamodel, looks up repositories with `Repositories`, builds handlers; fails with `IllegalStateException` if no repository exists), `KafkaEntityEventConsumer` (single `@KafkaListener(id="entityEventConsumer", topics="#{@entityEventTopics}")` routing by topic).
- `data-jpa-event-consumer-spring-boot-starter` — empty aggregator (`api` of the two modules above).
- `data-jpa-event-consumer-spring-boot-sample-app` — sample + tests (`SampleApplicationIT`, test-side `EventProducer`/`RemoteUserEntity` simulate the remote service; Testcontainers Postgres + embedded Kafka).
- `buildSrc` — convention plugin `jpa-events.java-convention` (Java 17 toolchain, Lombok, Spotless google-java-format 1.37.0, Spring Boot 4.2.1 BOM via Gradle `platform()` imports, Jackson 3 (`tools.jackson`) managed by the Boot BOM, GitHub Packages publishing, test filter `*Test|*IT|*CT`).

## Commands
- `./gradlew build` / `./gradlew test` (ITs need Docker; `SampleApplicationIT` runs 3 tests).
- `./gradlew spotlessApply` before committing (ratchets from `origin/main`).
- Run Gradle on **JDK 25**: google-java-format 1.37.0 does not run on JDK 17 and older versions (< 1.30.0) do not run on JDK 25. CI (`gradle.yml`, `gradle-publish.yml`) uses JDK 25 (Temurin); the compile toolchain stays Java 17.
- Release flow: squash-merge a PR to `main` (the PR title is the commit message; use conventional commits: `feat:`/`fix:` cut a release, `build:`/`ci:`/`docs:`/`chore:`/`refactor:` do not) -> the `release` job in `gradle.yml` runs `semantic-release` with a **GitHub App token** (`vars.RELEASE_APP_CLIENT_ID`, `secrets.RELEASE_APP_PRIVATE_KEY`; releases created with the default `GITHUB_TOKEN` do not trigger other workflows) -> the release triggers `gradle-publish.yml`, which builds and publishes to GitHub Packages. `gradle-publish.yml` can also be run by hand with a `tag` input. The version is the latest git tag without the leading `v` (`build.gradle`).

## Conventions & gotchas
- Package root: `com.github.spring.data.jpa.event.consumer[...]`.
- One handler per topic: `KafkaEntityEventConsumer` builds a `toMap` by topic, so two `@EventDriven` entities on the same topic would throw at startup.
- The two repos' `buildSrc` convention plugins are copies and have drifted before; when bumping Spring Boot, Spotless/google-java-format or the CI JDK, change both repos (currently both: Boot 4.2.1, google-java-format 1.37.0).
- Transitive dependencies Dependabot cannot update (it only edits declared versions) are pinned with Gradle constraints in the convention plugin (`snappy-java`, `lz4-java`); remove them once Boot's managed Kafka ships fixed versions. Prefer Spring Boot's managed versions otherwise.
- Kafka is the only transport. Keep the JSON contract compatible with the producer's `EntityEvent`.
- Don't create PRs/commit unless asked; develop on the assigned feature branch.
