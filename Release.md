We release `evee-protege-*` modules on github via the release page. The other modules (and some libraries we depend on like FAME, Graphstream ...) are published on maven central under groupId `io.github.de-tu-dresden-inf-lat`. The module `evee-protege-core` is published on maven central as well.

Publishing to maven is automated via the github action `release` that is triggered by a new (github) release. The action executes `mvn clean install`, uploads the zip-file created by `evee-protege-release` to the GitHub release, and then executes `mvn deploy -PsonartypeDeploy`. 

For more information refer to our internal wiki.