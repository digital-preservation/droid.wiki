# Organisation 
At the time of writing 10/06/2020, 
- github issues are prioritized in a [spreadsheet](https://docs.google.com/spreadsheets/d/1IhMbY4zQt7tlZcCnkL6JHkZr6u4dtQn9BDt7GtL4nhA/edit#gid=0), 
and are labelled on what our priorities are for the upcoming future ( [HIGH](https://github.com/digital-preservation/droid/labels/HIGH) / [MEDIUM](https://github.com/digital-preservation/droid/labels/MED) / [LOW](https://github.com/digital-preservation/droid/labels/LOW) )

- Please leave to the developers from The National Archives those labelled as [to-be-done-by-tna](https://github.com/digital-preservation/droid/labels/to-be-done-by-tna).

- If you want to start with something simple, not too technical, please consider [easy-task](https://github.com/digital-preservation/droid/labels/easy-task) labelled tasks. Some of them might be easy technically, but require a large amount of work, feel free to contribute even partially, any help is greatly appreciated.

- Please avoid taking tasks already assigned, or ask first how you can help if you want, to avoid duplicating any existing work.

- We organise our work in [GitHub Kanban board](https://github.com/digital-preservation/droid/projects)

# Implementation
* Create a branch to implement a single feature from master within the DROID repository or 
* Create a fork in your own space and do the implementation
* Once the implementation is finished, open A PR and get someone to review it
* Reviewers, once happy with the implementation may merge the changes into master

# Definition of Done

when you submit a new PR for review, please ensure
- **acceptance tests are provided if needed**
- build is successful on Github actions (mvn clean install on all supported JDKs)
- documentation is up to date 
   * github readme for common features
   * wiki for developer guidance, process release, etc
   * GUI or CLI help when relevant
   * GUI user guide > new features if new significant features
- behaviour between Command Line Interface and Graphic User Interface is consistent (they should offer the same features when possible)

for the reviewer
- code reviewed
- acceptance tests run locally if any provided