<img src="https://wcm.io/images/favicon-16@2x.png"/> github-action-maven-settings
======

Composite GitHub Action that installs the central Maven settings for wcm.io builds as `~/.m2/settings.xml`.

The settings in [settings.xml](settings.xml) are maintained in this single place for all builds that use the wcm.io GitHub Actions for Maven. They configure the repositories to download dependencies from, e.g. mirrors of Maven Central to avoid rate limiting, and the server credentials for deployment. When repositories or mirrors have to be changed, a new release of this action applies the change to all builds.

The `.maven-settings.xml` files in the project repositories are only used for local builds, and are not used by the GitHub Actions.

This action is used by these actions, so it is not required to add it to workflows using them:

* [github-action-maven-build](https://github.com/wcm-io-devops/github-action-maven-build)
* [github-action-maven-build-sonar](https://github.com/wcm-io-devops/github-action-maven-build-sonar)
* [github-action-maven-deploy](https://github.com/wcm-io-devops/github-action-maven-deploy)
* [github-action-maven-deploy-site](https://github.com/wcm-io-devops/github-action-maven-deploy-site)

Usage example in a custom workflow:

```yaml
steps:
  - name: Setup JDK
    uses: actions/setup-java@v6
    with:
      distribution: temurin
      java-version: 25
      overwrite-settings: false

  - name: Maven Settings
    uses: wcm-io-devops/github-action-maven-settings@v1

  - name: Maven Build
    run: ./mvnw -B clean verify
```

The settings are installed as user settings (`~/.m2/settings.xml`) and not passed with `-s`, so nested Maven invocations (e.g. integration tests with maven-invoker or archetype tests) use them as well. Passing `-s` to Maven replaces them. An existing `~/.m2/settings.xml` is replaced, so run this action after `actions/setup-java`.

The path of the installed file is available as output `settings-file`.

## Settings

* Profile `default` (always active): repositories and plugin repositories, in this order:
  * Google mirror of Maven Central (tried first to reduce requests to Maven Central)
  * Maven Central (for artifacts not yet synced to the mirror)
  * Sonatype Central snapshots
  * Apache snapshots
* Profile `nodejs-proxy` (not active by default): proxy repository to download NodeJS binaries, e.g. for nodejs-maven-plugin. To enable it, set the environment variable `WCMIO_NODEJS_PROXY` to `true` in the workflow, e.g. for the whole job:
  ```yaml
  jobs:
    build:
      env:
        WCMIO_NODEJS_PROXY: true
  ```
  Environment variables are inherited by nested Maven invocations as well (e.g. integration tests with maven-invoker or archetype tests).
* Servers `sonatype-central` and `sonatype-central-snapshots` with credentials from environment variables `SONATYPE_USERNAME` and `SONATYPE_PASSWORD`.

## Releasing

Push a stable `vX.Y.Z` tag to release. The floating `vX` and `vX.Y` tags are updated automatically by [github-action-update-version-tags](https://github.com/wcm-io-devops/github-action-update-version-tags).
