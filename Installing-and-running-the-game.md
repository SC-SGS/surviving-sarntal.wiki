## Purpose

This page explains how users can install and run the game 'Surviving Sarntal'.

## Dependencies

If you are running the game for the first time, make sure, you have all dependencies installed by running the setup script.

```
source build-utils/setup_run.sh
``` 
This will install the following dependencies on your machine:

**TODO**

For a more extensive list of dependencies, needed for testing, code coverage and more, run the test setup script instead.

```
source build-utils/setup_test.sh
``` 
This will install the following dependencies in addition to the ones mentioned above on your machine:

**TODO**

## Running the Game

Having installed the dependencies, execute the [run script](https://gitlab-sim.informatik.uni-stuttgart.de/vezenkas/surviving-sarntal/-/blob/main/build-utils/run.sh?ref_type=heads) in order to run the game. 

```
source build-utils/run.sh
```

## Testing the Game

There are multiple options for testing the game at your disposal. To execute the unit tests with coverage, run

```
source build-utils/test.sh
```

To run with coverage, run

```
source build-utils/run_with_cov.sh
```

To get a combined coverage report, run

```
source build-utils/test_and_run_with_cov.sh
```

The coverage reports are saved as `cmake-build-debug/coverage/reports/index.html` and can be opened with any browser and some IDEs.

