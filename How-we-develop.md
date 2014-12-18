On this page, we describe the development process that all team members contributing to TestRoots must adhere to.

# Getting started
1. Install Eclipse. Details under section IDE on this page. (Optional: Install Eclipse plugins.)
2. Install Maven.
3. Clone Git repository branch master.
4. Cd to Git repository and `mvn clean verify`. This must succeed.
5. Open Eclipse, and import all Eclipse projects from the main directory of the git repository.
6. Everything should compile.
7. Execute the Unit tests as `Run As > JUnit tests`. All tests must succeed.
8. Execute the SWTBot UI tests as `Run As > JUnit Plugin tests`. All tests must succeed.
9. Install the WatchDog Plugin either from your local build or from the website. `Open Help > Install New Software ... > Add`.
10. To install your home-built version of WatchDog, click on `Local`. Once you ran step (4), your local build is located under `<Git repository>/p2updatesite/target/repository`. Add this folder. Follow the instructions in the dialogue and restart Eclipse to activate WatchDog. **or**
11. To install the latest official WatchDog release, enter `http://www.watchdog.testroots.org/updatesite` as location. Follow the instructions in the dialogue and restart Eclipse to activate WatchDog.
Have a look at the section "Workflow" to get to know how we develop.
The latest development build is storred under `http://www.watchdog.testroots.org/updatesite_snaphsot` (checked-out automatically and built on master).

# Workflow
1. Create new issue in issue tracker https://github.com/TestRoots/watchdog/issues.
2. Create local branch in git: `git branch your_branch`
3. Make your modifications. Every commit must reference the issue id from (1).
5. Make sure `mvn clean verify` builds correctly.
4. Once your work is complete, push the local branch to remote: `git push --set-upstream origin your_branch`
5. File a pull request on the remote branch for integration to `master`.

# IDE
WatchDog is an Eclipse plugin. At the moment, it is built and written for Java 1.7. Following the "eat your own dog food" principle, we use the Eclipse IDE for its development. You need the [Eclipse for RCP and RAP Developers](http://www.eclipse.org/downloads/packages/eclipse-rcp-and-rap-developers/keplersr1) version. All developers should have WatchDog installed and running in their development instance of the IDE. It is paramount to use Eclipse, as it will automatically enforce our code style when saving.

As our headless build tool we are using Maven. As a developer, you need Maven, even if you do not regularly want to use it for building.

Optional: For Maven IDE support, you need [m2e](https://www.eclipse.org/m2e/download/) for IDE-supported POM.xml-file editing. As we are also using [Tycho](https://eclipse.org/tycho/), you need the tycho configuration connector in m2e's marketplace.

# Issue Task Manager
We manage our issues and tasks in Github. Every commit must reference an issue on Github in its commit message, like so #(issueId). If a commit closes an issue, this can be done via fixes #(issueId). Non-technical tasks can and should also be managed via Github's issue manager.

# Build dependencies
Eclipse plugins are OSGI bundles. As such, they are Manifest-first in the maven build process and therefore cannot use Maven's pom-first dependency resolution mechanism. Therefore, we manage our dependencies manually in the lib folder.

# Continuous Integration
We use Travis CI as our build server. It can be reached under https://travis-ci.org/TestRoots/watchdog. 

At the moment, our build status is ![](https://api.travis-ci.org/TestRoots/watchdog.png?branch=master).

# Testing
Being quality-driven, WatchDog makes extensive use of both unit and UI tests. JUnit is the test driver for both kinds of tests; the JUnit tests are collected in an Eclipse fragment project, complementing the original IDE plugin. This "merges" the unit tests into the original project, as if they were located in one project. However, they are still separate projects, so that on building the project our artefact does not contain the unit tests.

# Code Review
Every change must undergo code review before acceptance into the main branch. This is done by developing on your own local branch, and then filing a pull request for the branch. Another member of the team will review the pull request, and give you feedback.

# Teamscale
We use Teamscale as a dashboard to monitor our general product quality. Register yourself here: https://demo.teamscale.com The number of findings in our product should be kept as low as possible. 

# Creating a new release
Builds are created automatically every 10 minutes.
Creating a new relase involves increasing the version number in several places.
To make things easier, you can use this command (to bump from 1.0.1 to 1.0.2 in this example):
`find . -type f ! -path "*.git*" ! -path "*/libs/*" | xargs sed -i 's/1\.0\.1/1\.0\.2/g'`
Please check the diff before committing!