### Prerequisites

* Contents checks

    Check the [JBWS JIRA](https://redhat.atlassian.net/jira/software/c/projects/JBWS/issues) to make sure all the must-have features or issues are included

* Quality / testing gate
    - Make sure the CI is passing/green as expected.
    - Check if other components are affected by some major or critical CVE and evaluate whether they would require an upgrade
* PR queue
    - Review the PR queue and check all desired contributions are included
* Branch preparation
    - _Optional_ - Branch the codebase in preparation for the release if necessary
* JDK and Maven to build the release
    - Check the JDK version to run the build is at least 11
    - Maven version is latest or recently released

### Source Tagging
`maven-release-plugin` is the maven plugin we used to tag and change the development version:

``` mvn release:prepare -DpushChanges=false -DskipTests=true```

This is interactive command, so make sure you input the correct release version information. 
The tag is not published, and only available locally.

### Publishing Artifacts
Check the version in the POM files, both in the `main` branch and in the release tag.
Feel free to inspect and validate the commits via `git log`, too.

Once everything  is set up, checkout the release tag:

```git checkout new-tag-version```

#### Uploading artifacts to the JBoss staging repository

```mvn clean deploy -Pjboss-release -DskipTests=true```

The command will require a passphrase to access the GPG key used to sign the artifacts.
 
The artifacts correctness should be validated at this point. The process can differ, but accessing the Nexus 3 instance is required.


#### Promoting the release

Once the staging release is validated, it can be promoted to the JBoss Maven repository by executing the following command:

```mvn nxrm3:staging-move -DskipTests=true```

If the validation fails, the staging release can be deleted with the following command:

```mvn nxrm3:staging-delete -DskipTests=true```

Once a release is promoted it cannot be deleted, so this is a good moment to push the release tag and the `main` branch upstream.
A job will synchronize the release artifacts with Maven Central.