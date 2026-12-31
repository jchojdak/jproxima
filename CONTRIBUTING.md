# Contributing to JProxima

## Java formatting

Use JDK 21 and the Maven Wrapper from the repository root. On Windows,
use `mvnw.cmd` in place of `./mvnw`.

Format production and test sources across all modules before submitting a pull request.

```sh
./mvnw spotless:apply
```

Review the diff, then run the same read-only formatting check as the
**Code Formatting** job in GitHub Actions.

```sh
./mvnw spotless:check
```

For a full build including tests and the formatting check, run
`./mvnw clean verify`.

Spotless uses Palantir Java Format and manages imports. The root
`pom.xml` pins both versions. EditorConfig provides editor defaults.
No IDE plugin is required.
