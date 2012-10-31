This details the steps required to release DROID.

## Updating DROID with the latest Signatures
1. Get the latest PRONOM Signature file (e.g. DROID_SignatureFile_v65.xml) and replace the existing Siganture files in _droid-results/src/main/resources and droid-command-line/src/test/resources/signatures_

2. Update the DROID tests 

3. Get the latest PRONOM Containers Signature file (e.g. container-signature-20120829.xml) and replace the existing Containers Signature file in _droid-container/src/main/resources_

4. Ensure that the SCM sections of the pom.xml files use the SSH URIs and not the HTTPS URIs. e.g. 
```xml
<scm>
 <connection>scm:git:git@github.com:digital-preservation/droid.git</connection>
 <developerConnection>scm:git:git@github.com:digital-preservation/droid.git</developerConnection>
 <url>scm:git:git@github.com:digital-preservation/droid.git</url>
</scm>
```

5. _git commit -a && git push_

## Building DROID

1. Get a fresh copy of the GitHub repo: _git clone [git@github.com:digital-preservation/droid.git](git@github.com:digital-preservation/droid.git)_

2. Clean out any forward dependencies: _rm -rf ~/.m2/repository/uk/gov/nationalarchives_

3. mvn clean install

## Configuring Maven to Release to Maven Central

1. To publish to Maven Central you should follow steps 1 through 5 from here: [https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide)

2. You then need to modify your Maven settings file (i.e. ~/.m2/settings.xml) to contain the following:

```xml
<settings>
  ...
  <servers>
    <server>
      <id>sonatype-nexus-snapshots</id>
      <username>your-jira-id</username>
      <password>your-jira-pwd</password>
    </server>
    <server>
      <id>sonatype-nexus-staging</id>
      <username>your-jira-id</username>
      <password>your-jira-pwd</password>
    </server>
  </servers>
  ...
</settings>
```

## Releasing DROID

1. Run _mvn release:prepare_. The options presented to you on the console should make sense, and if so you can go with all the defaults.

  * If 1. does not go well, then run _mvn release:rollback_, and figure out what went wrong.

2. Finally, run _mvn release:perform_

3. Your release artifacts will now be in the appropriate _target_ folders and a copy will have been pushed to then Maven Central Staging repository.

## Publishing to Maven Central
1. To release the artifacts to Maven Central from the staging repository, simply follow the instructions in section _8a. Release It_, here: [https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-8a.ReleaseIt](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-8a.ReleaseIt)