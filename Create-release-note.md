# Release note
here are the tool and configuration used to create the release note:

https://github.com/spring-io/github-release-notes-generator

application.yaml

```
releasenotes:
  github:
    organization: "digital-preservation"
    repository: "droid"
  sections:
  - title: "Enhancements"
    emoji: ":star:"
    labels: ["enhancement"]
  - title: "Bugs"
    emoji: ":beetle:"
    labels: ["bug"]
  - title: "Dependency updates"
    emoji: ":arrow_up:"
    labels: ["dependencies"]
```

command line to run on linux:

```
java -jar github-release-notes-generator.jar --spring.config.location=application.yaml 6.5 release-notes.md
```