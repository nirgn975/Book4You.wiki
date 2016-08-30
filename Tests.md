# Tests
  * Unit tests (Backend)
    The backend tests where written using [JUnit](http://junit.org/junit4/) version 4. Tests are located at the `server/src/test/java/com/book4you/EntityName` where `EntityName` is the name of the entity, and each file contain only the tests that are test the specific entity.
  * Behavior-driven development (Frontend)
    The frontend tests where written with [Jasmine Testing Framework](http://jasmine.github.io/). Each component has it's own test suit (`componentName.spec.ts`) in his component directory.

# Travis
The project is hooked to [Travis CI](travis-ci.org) and run the tests (unit tests and BDD tests) for each `commit` in the `master` branch, and each commit for every PR (`pull request`).
The file `.travis.yml` that located in the root of the project contains the configuration of the project in Travis.