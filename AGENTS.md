# AGENTS.md

This library provides the Log4j 2 `SQS` appender for Java and Mule applications.

## Build and test

- Use JDK 17 and the checked-in Maven wrapper. The library compiles with `--release 8`;
  keep production code within Java 8 language and JDK APIs.
- Full build and test: `./mvnw -B -ntp clean verify` (about one minute with a warm cache).
- One test class: `./mvnw -B -ntp -Dit.test=ExistingConfigCompatibilityTest -DfailIfNoTests=true verify`.
- Failsafe runs all `*Test.java` classes against the packaged JAR. Surefire is disabled,
  so the `test` phase alone does not validate a fix. Reports are in `target/surefire-reports`.
- Run with Docker available and port 4566 free. Maven starts and stops LocalStack for
  SQS and S3 tests using fixture credentials. The LocalStack pin in `pom.xml` avoids
  requiring a paid auth token. `-DskipITs=true` skips both tests and container startup.
- Before submitting a fix, run full verification and report any checks you could not
  run. On PRs to `main`, [build.yml](.github/workflows/build.yml) tests Log4j 2.26.1,
  then reruns the suite with the same JAR on Log4j 2.20.0 and 2.25.5. Check both the
  `Build` and `Log4j-compatibility` jobs.

## Where to make changes

- `src/main/java/com/avioconsulting/log4j/sqs/`: `SqsAppender.java` defines the
  plugin and builder; `SqsManager.java` owns routing, and `SqsLimits.java` defines
  the distinct single-message and batch limits.
- `src/main/java/com/avioconsulting/log4j/sqs/processor/`: Check the selected
  processor for changes to oversized-message handling.
- `src/main/java/com/avioconsulting/log4j/sqs/client/`: Check the AWS client
  for changes to batching, queue lookup, upload errors, or shutdown.
- `src/test/java/com/avioconsulting/log4j/sqs/`: Use `ExistingConfigCompatibilityTest`
  for plugin discovery and existing XML behavior, `SqsManagerRoutingTest` for
  routing, and `client/AwsConnectorClientTest.java` for transport and lifecycle behavior.
- `samples/mule-sqs-appender-test/` is a separate Mule sample for manual reproduction;
  root Maven verification does not build it.

## Compatibility

- Treat the `SQS` plugin name, the documented XML attributes and defaults, and
  `SqsAppender`'s public constructor and builder as downstream interfaces. Preserve
  existing configuration behavior when fixing bugs; get maintainer review for
  intentional changes to that behavior.
- Keep the legacy `largeMessagesEnabled` fallback and the accepted
  `maxInflightOutboundBatches` attribute covered when changing the builder.
- Changes to message limits should cover both the 256 KiB batching cutoff and
  the separate 1 MiB SQS limit. For FIFO changes, preserve the documented part
  format used by consumers to reconstruct messages.
- Update [Readme.md](Readme.md) and check the Mule sample if documented
  configuration or behavior changes. [CODEOWNERS](CODEOWNERS) identifies the reviewing team.

## AI issue triage

- Use existing labels: `bug` for behavior that contradicts the documented contract,
  `enhancement` for a new capability, `question` for usage or missing reproduction
  details, and `duplicate` when linking to an earlier report with the same problem.
- Ask for the appender, resolved Log4j, and Java versions; for Mule, also ask for
  the Mule runtime version and deployment target (including CloudHub generation).
- Ask for the smallest sanitized `log4j2.xml` excerpt showing the `SQS` appender,
  layout, and logger wiring; minimal steps using a synthetic log message; and the
  expected and observed behavior with the relevant Log4j status logger output.
- For routing or delivery issues, ask for the encoded message size in bytes,
  `maxMessageBytes`, `largeMessageMode`, batch settings, and queue type and
  `MaximumMessageSize` where relevant. For shutdown issues, ask about the timing
  of the final log event relative to shutdown and the configured timeout.
- Use placeholders for AWS credentials, tokens, account IDs, resource names,
  endpoints, and customer data. Prefer the existing LocalStack tests for a repeatable
  reproduction.
