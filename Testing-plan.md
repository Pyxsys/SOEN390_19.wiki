# 1 Testing Procedure

## 1.1 Unit Testing
With regards unit testing we chose to use 2 possible unit testing frameworks which we will explain in depth in the following sections.
### 1.1.1 JUnit

We will be using JUnit as one of our testing frameworks for our Unit tests. The reason we chose to use JUnit is because we chose to use Java for our backend. JUnit is also a very widely used program for unit testing in Java and so it will be much easier for others to use and test our software. Our team also has had experience in using JUnit from prior classes and so it will be easier for us to use and work with. JUnit can be installed by following the instructions at https://junit.org/junit5/.

### 1.1.2 Jest

We will also be using Jest as one of our testing frameworks for our Unit tests. Jest is a JavaScript unit testing framework which aims for simplicity. We decided to use Jest for several reasons, the first reason is because it works well with Node JS which we plan on using as well. Jest also seems to be good because it seems to promote itself as something easy to set up. More information about Jest can be found at https://jestjs.io/.

### 1.2 Test Execution on Pull Requests

For our project we will be using Travis CI. Travis is a continuous integration service which can be used to build and test repositories in GitHub. We will most likely be using this because this is what we have the most amount of experience with. It has very good integration with GitHub and can be run on projects using Java and JavaScript which is what we need. for our project. It can also be connected with coverage and static analyzers.

We will be using SonarCloud for code analysis and to detect quality issues upon pull requests being made. SonarCloud uses the static code analysis approach to allow for easrly detection of issues in order to increase the overall quality of the code. We already have SonarCloud configured with our repository on GitHub.

### 1.3 Code coverage

With regards to code coverage we will be using OpenClover. OpenClover is a code coverage program which can be used on Java and JavaScript which is good for us since our program will most likely be using both. Information about OPenClover can be found at http://openclover.org/index.
# 2. Weekly activities

### 2.1 Weekly Tests

Because builds are made after every pull request we will do weekly reviews to check why builds failed (any). We will then set out to address these bugs and assign who will fix them.

Weekly review of bugs:

Verify that “fixed” bugs are really fixed and do not persist.
Rank bugs relative to their urgency as well as the progress of the project as a whole.
Generate a weekly report of fixed bugs (if needed).

