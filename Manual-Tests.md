# Introduction

To test and demonstrate the features of Jet, the SDK comes with a manual test application. The tests are generally more complicated than the unit tests that involves longer run time and collection of API calls. The manual tests are closer to the real-world use cases, so it is useful to take them as SDK examples. The tests normally output data files which can often be rendered into images or even movie clips (instruction will be followed).

# Basic Usage

## Executing a Test

The test app can be executed by running:

    bin/manual_tests <name_of_the_test>

For example, the following command line:

    bin/manual_tests AnimationTests.OnUpdateSine

will execute the test from 

    src/tests/manual_tests/animation_tests.cpp

and write output files to 

    manual_tests_output/Animation/OnUpdateSine

It is possible to run entire tests, although it's not recommended. Unlike the unit tests, the manual tests may take up to several minutes (depending on the machine) to finish a single test.

## Visualizing Test Results

After executing the earlier test, you may notice a bunch of `.npy` files generated under the output directory. In this particular test, those are data points generated from the tests for each animation frame. To visualize the result, run the following command:

    bin/render_manual_tests_output

This will generate a file under

    manual_tests_output/Animation/OnUpdateSine/data.#line2.mp4

