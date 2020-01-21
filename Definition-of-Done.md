# Definition of Done

when you submit a new PR for review
- **custom acceptance tests defined if needed**
- build pass on travis and appveyor (mvn clean install on all supported JDKs)
- keep documentation up to date 
* * github readme for common features
* * wiki for developer guidance, process release, etc
* * GUI or CLI help when relevant
* * GUI user guide > new features if new significant features
- behaviour between Command Line Interface and Graphic User Interface consistent (they should offer the same features when possible)

for the reviewer
- code reviewed
- acceptance tests run locally if any provided