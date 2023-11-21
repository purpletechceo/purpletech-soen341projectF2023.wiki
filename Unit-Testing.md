![](https://github.com/purpletechceo/purpletech-soen341projectF2023/blob/main/Wiki/Unit%20Testing.png)

Unit tests are a category of software tests designed to evaluate individual program components or functions in isolation, ensuring their correct functionality. The primary objective of unit testing is to confirm that each code unit, such as functions, methods, or classes, performs its intended tasks accurately.

In the provided example, there is a Python script named `mortgageCalculator.py`, which houses a function called `calculate_mortgage` for computing monthly mortgage payments. To ascertain the correctness of this function, a set of unit tests has been created using the Python `unittest` framework. These tests are organized within the `TestMortgageCalculator` class and cover multiple scenarios to validate the behavior of the `calculate_mortgage` function.

The following explains how to employ these unit tests and introduces the usage of `pytest` as an alternative testing framework:

### Using `unittest` (as exemplified in the provided sample):

1. At the outset of the script, the `unittest` module is imported:

```python
import unittest
from mortgageCalculator import calculate_mortgage
```

2. A test class is defined, inheriting from `unittest.TestCase`. Inside this class, individual test methods are created, each commencing with the word "test_" to represent distinct test scenarios.

3. Within each test method, the `assert` methods provided by `unittest.TestCase` are utilized to verify whether the actual results align with the expected outcomes for a given scenario. These assertions include `self.assertEqual`, `self.assertAlmostEqual`, or `self.assertRaises` as applicable.

4. The unit tests are executed by running the script. In the absence of any test failures, no output is displayed. Conversely, if any tests fail, error messages indicating which test(s) failed and the reason for the failure will be presented.

### Using `pytest` (an alternative testing framework):

`pytest` is a widely adopted testing framework that simplifies the process of composing and executing tests. Here's how to employ `pytest` with the provided example files:

1. If not already installed, `pytest` can be installed via the following command:

```bash
pip install pytest
```

2. A Python file designated for tests, such as `test_mortgage_calculator.py`, should be created. Unlike `unittest`, there is no need to define a test class; instead, test functions can be written without inheriting from a specific class.

```python
# test_mortgage_calculator.py

from mortgageCalculator import calculate_mortgage

def test_scenario_01():
    # Scenario 01: Valid inputs, no errors
    principal = 300000
    annual_interest_rate = 4.0
    num_years = 30

    expected_result = 1432.25  # Expected monthly payment

    result = calculate_mortgage(principal, annual_interest_rate, num_years)
    assert result == expected_result

# Additional test functions can be added for other scenarios...
```

3. Open a terminal and navigate to the directory where your test file and the `mortgageCalculator.py` script reside.

4. Execute the tests using the `pytest` command:

```bash
pytest
```

`pytest` will automatically identify and run all test functions within the test file and provide a report on the test results.

In this example, both the `unittest` and `pytest` approaches serve the same purpose: validating the correctness of the `calculate_mortgage` function across various scenarios. The key distinction lies in the testing framework employed and the structure of the test code. `pytest` offers a more concise and readable format for writing tests, making it a favored choice among Python developers.