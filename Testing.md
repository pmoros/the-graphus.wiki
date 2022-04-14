## Unit test
Unit testing allows us to see how a specific unit of functionality behaves, independently of the other units, we just care about the input it handles and the expected output. A unit test must be completely independent, here is when **mocking** comes, if for any reason we need something from another function, we can create our dummy function and specify its return to mock it.

We will need a way to return multiple values when we are mocking, a value for each case we handle, that is when **side effects** take place in the testing process. Side effects are a list of return values for our mock function. It may be necessary to initialize other objects to objects in the side effects return list, for this purpose we can use **Mock** to create a dummy object.

### Using unittest
#### Libraries and header
```python
# pylint: disable=missing-module-docstring
# pylint: disable=missing-class-docstring
# pylint: disable=missing-function-docstring

from tkinter.filedialog import test
from unittest import TestCase, main
from unittest.mock import patch, Mock
```
The `patch` function takes a string which is the method that is supposed to replace. This method will be replaced with a mock object, that can be received as a parameter in the test method, we prefix this parameter with mock so it's clear what we are mocking. If we call inside our test a function that is dependent on the function we are mocking, the return of the mock will be passed.

> Mocking can be tricky

* **Run the test cases:** `python -m unittest discover -s "tests/unit/" -p "test_*.py"`
* **Generate coverage report (coverage.xml):** `coverage run --source python_learning -m unittest discover && coverage xml -i`

## Integration test
It is considered best practice to write integration and unit test at the same time, because usually we are working in paralell in different features and we want to see how they work together.