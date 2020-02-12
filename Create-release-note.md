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
  - title: "Security, Test"
    emoji: ":computer:"
    labels: ["security","test"]
  - title: "Dependency updates"
    emoji: ":arrow_up:"
    labels: ["dependencies"]
```

command line to run on linux:

```
java -jar github-release-notes-generator.jar --spring.config.location=application.yaml 6.5 release-notes.md
```

A couple of useful linux shell commands to help with the editing (extract PR, issues, sort contributors) :

```
cat release-notes.md | grep -v "/pull/" | copy
cat release-notes.md | grep -v "/issues/"
cat release-notes.md | grep "\[@" | sort
```