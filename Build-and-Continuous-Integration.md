Our build and continuous integration / deployment is based on Maven and GitHub Actions.

Maven is used to build the projects, perform tests, create the packages and publish them. GitHub Actions are used for performing continuous integration and deployment by automatically executing the Maven build on the GitHub repository (pull requests, nightly builds and releases) and deploying the created packages to a snapshot or release (in case of a release tag) repository.

*to do*
