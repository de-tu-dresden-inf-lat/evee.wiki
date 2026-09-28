We release `evee-protege-*` modules on github via the release page. The other modules (and some libraries we depend on like FAME, Graphstream ...) are published on maven central under groupId `io.github.de-tu-dresden-inf-lat`.

Publishing to maven is autaomated via the github action `release` that is triggered by a new (github) release. The action essentially executes `mvn clean deploy -PsonartypeDeploy`. 

For more information refer to our internal wiki.