## Development Environment
Setup your development environment according to the instructions in [[Getting Started]].

## Naming Conventions
### Acronyms
We have the policy to write acronyms of three of more letters in camel/pascal case, i.e., all but the first letter are written in lowercase. For example, classes may be named `Uuid` and `Uri`, variables may be named `uuid` and `uri`. This is particularly useful for readability when having compound names such as `UuidResolver`. We also use this notation when referring to concepts provided by existing libraries, frameworks or the like that use a different notations. For example, when referring to an EMF namespace URI, which is called `nsURI` in EMF, we will call it `nsUri`.

## Contribution Workflow
To contribute to a Vitruv project, please fork the appropriate project or (as an organization member) create a new branch. If you think that your contribution is complete and should be integrated, open a pull request with an expressive description. We will review the modifications and comment on them or merge them. In addition, automatic status checks are performed, which include compilation, tests and quality analysis defined in the project. Branches in the respective repository can directly be merge into the main branch, while branches from forks should be merged into a different repository branch first, as code quality analysis can only be performed for PRs from repository branches.

*It is not possible for anyone to directly push to the main branch of a project. Every modification has to be merged from a pull request.*

Ensure that the Maven build of the project works successfully before setting the PR as *ready for review*. Often, locally cached artifacts make the build work although it does not succeed on the build server, so ensure that your build also works for a clean workspace state. In addition, please ensure that your code is free of warnings.

## Release Workflow
To create a release for one of the projects, execute the following steps:
1. switch to the `main` branch and pull the most recent changes
1. use the script `.github/prepare-release` in the respective repository, which
    - creates a new branch
    - creates a commit with the release version for the artifacts titled, e.g., `[Release] Version 3.1.7`
    - creates a commit with the new snapshot version for the artifacts titled, e.g., `[Release] Update version to 3.2.0-SNAPSHOT`
    - usage: `.github/prepare-release <release-version> <snapshot-version>`, e.g., `.github/prepare-release 3.1.7 3.2.0`
    - *note:* the `prepare-release` script automatically sets the version of the Vitruvius dependencies to the same (release/snapshot) version as the version of the project in which it is executed
1. push the created branch and create a PR on the `main` branch
1. create a new GitHub release with the following settings
    - tag: `v<release-version`, e.g., `v3.1.7`
    - target: the commit with the release version (**not the latest commit!**) titled, e.g., `[Release] Version 3.1.7`
    - use the generated release notes
    - title: `Release v<release-version`, e.g., `Release v3.1.7`
1. check that the automatically started workflow finishes successfully