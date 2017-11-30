[Download the latest release](https://github.com/kellyethridge/SimplyVBUnit/releases)

Sometimes you want to test a method using many values. You could create explicit unit-tests for each scenario you wish to test, but with SimplyVBUnit multiple test scenarios can easily be created by implementing the <b>ITestCaseSource</b> interface on a test class.

By implementing this interface, you are given the ability to define multiple scenarios for unit-tests that accept parameters in their method signature.

![Multiple Scenarios.](https://github.com/kellyethridge/gh_images/blob/master/simplyvbunit/multiple_scenarios.png)

When <b>ITestCaseSource</b> is implemented, a set of cohesive tests can be defined. 

Sometimes the assertion made in the test isn't the one needed for a specific scenario. One solution is to create another test method utilizing the specific assertion required. However, <b>ITestCaseSource</b> allows for return values from the test method and invoking a unique assertion constraint for each defined scenario.

An updated test method demonstrates utilizing a return value.

![Multiple Scenarios 2.](https://github.com/kellyethridge/gh_images/blob/master/simplyvbunit/multiple_scenarios2.png)

As you can see, creating multiple test scenarios can be done very easily, allowing you to focus on your code instead of building similar test methods.