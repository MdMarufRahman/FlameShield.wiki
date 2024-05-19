# Unittest-Unit testing framework

### Python Unit Test Module: https://docs.python.org/3/library/unittest.html

## Overview

"unittest" is a built-in Python module used for creating and running tests. It allows developers to write test cases, organize them into test suites, and run them using test runners, ensuring that the code behaves as expected.

## Test Fixture

A test fixture represents the preparation needed to perform one or more tests, and any associated cleanup actions. This can include:

* Setting up databases
* Creating temporary directories or files
* Configuring test data

In "unittest", fixtures are usually implemented using the setUp() and tearDown() methods.

Example:

```python
import unittest

class MyTestCase(unittest.TestCase):

    def setUp(self):
        # Code to set up test fixture, e.g., create a test database
        self.test_data = [1, 2, 3]

    def tearDown(self):
        # Code to clean up after the test, e.g., delete test database
        self.test_data = None
```
## Test Case

A test case is the smallest unit of testing. It checks for a specific response to a particular set of inputs. In "unittest", test cases are defined by creating methods within a "unittest.TestCase" subclass.

Example:

```python
class MyTestCase(unittest.TestCase):

    def test_sum(self):
        self.assertEqual(sum([1, 2, 3]), 6)

    def test_upper(self):
        self.assertEqual('foo'.upper(), 'FOO')
```
## Test Suite

A test suite is a collection of test cases, test suites, or both. It allows you to group tests that should be executed together. In "unittest", you can create a test suite by instantiating "unittest.TestSuite" and adding test cases to it.

Example:

```python
def suite():
    suite = unittest.TestSuite()
    suite.addTest(MyTestCase('test_sum'))
    suite.addTest(MyTestCase('test_upper'))
    return suite
```

## Test Runner

A test runner is a component that orchestrates the execution of tests and provides the results to the user. "unittest" includes a text-based test runner by default, which outputs results to the console.

Example:

```python
if __name__ == '__main__':
    runner = unittest.TextTestRunner()
    runner.run(suite())
```

## Full Example
Here's how all these components come together in a complete example:

```python
import unittest

class MyTestCase(unittest.TestCase):

    def setUp(self):
        self.test_data = [1, 2, 3]

    def tearDown(self):
        self.test_data = None

    def test_sum(self):
        self.assertEqual(sum(self.test_data), 6)

    def test_upper(self):
        self.assertEqual('foo'.upper(), 'FOO')

def suite():
    suite = unittest.TestSuite()
    suite.addTest(MyTestCase('test_sum'))
    suite.addTest(MyTestCase('test_upper'))
    return suite

if __name__ == '__main__':
    runner = unittest.TextTestRunner()
    runner.run(suite())
```
## Usage

* Import unittest
* Test name must start with test_
* From terminal run command: python file_name.py

### Testing these methods:

```python
def add(x, y):
    return x + y


def subtract(x, y):
    return x - y


def multiply(x, y):
    return x * y


def divide(x, y):
    if y == 0:
        raise ValueError('Can not divide by zero!')
    return x / y
```

### Test Class

```python
import unittest
import calc


class TestCalc(unittest.TestCase):

    def test_add(self):
        self.assertEqual(calc.add(10, 20), 30)
        self.assertEqual(calc.add(-5, 15), 10)

    def test_subtract(self):
        self.assertEqual(calc.subtract(50, 30), 20)
        self.assertEqual(calc.subtract(5, 15), -10)

    def test_multiply(self):
        self.assertEqual(calc.multiply(10, 20), 200)
        self.assertEqual(calc.multiply(3, -9), -27)

    def test_divide(self):
        self.assertEqual(calc.divide(50, 10), 5)
        self.assertEqual(calc.divide(28, 4), 7)


if __name__ == '__main__':
    unittest.main()
```


