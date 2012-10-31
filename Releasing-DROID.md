This details the steps required to release DROID.

## Updating DROID with the latest Signatures
1. Get the latest PRONOM Signature file (e.g. DROID_SignatureFile_v65.xml) and replace the existing Siganture files in droid-results/src/main/resources and droid-command-line/src/test/resources/signatures

2. Update the DROID tests 

3. Get the latest PRONOM Containers Signature file (e.g. container-signature-20120829.xml) and replace the existing Containers Signature file in droid-container/src/main/resources

4. Ensure that the SCM sections of the pom.xml files use the SSH URIs and not the HTTPS URIs. e.g. 
<scm>
  <connection>scm:git:git@github.com:digital-preservation/droid.git</connection>
  <developerConnection>scm:git:git@github.com:digital-preservation/droid.git</developerConnection>
  <url>scm:git:git@github.com:digital-preservation/droid.git</url>
</scm>

5. git commit -a && git push

## Building DROID

1. Get a fresh copy of the GitHub repo: git clone git@github.com:digital-preservation/droid.git

2. Clean out any forward dependencies: rm -rf ~/.m2/repository/uk/gov/nationalarchives

3. mvn clean install

## Configuring Maven to Release to Maven Central

1. To publish to Maven Central you should follow steps 1 through 5 from here: https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide

2. You then need to modify your Maven settings file (i.e. ~/.m2/settings.xml) to contain the following:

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

## Releasing DROID

1. Run 'mvn release:prepare'. The options presented to you on the console should make sense, and if so you can go with all the defaults.

1.1. If 1. does not go well, then run 'mvn release:rollback', and figure out what went wrong.

2. Finally, run 'mvn release:perform'

3. Your release artifacts will now be in the appropriate /target folders and a copy will have been pushed to then Maven Central Staging repository.

## Publishing to Maven Central
