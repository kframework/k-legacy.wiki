### Integration testing

We currently use [Codeship](https://codeship.com) for integration testing. [Codeship](https://codeship.com) uses github for authentication and requires access to the repository to set the hooks. We have created a separate github user, @kframework-bot, which has full access to the kframework repository. To adjust any integration test settings, login into Codeship using this github user, select the project, and go to the "Test Settings" page under "Project Settings". 

For documentation, the "Setup Commands" contains:
```
jdk_switcher use oraclejdk8
```
and the "Test commands" contains:
```
mvn verify
```
