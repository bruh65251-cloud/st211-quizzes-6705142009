# Automated Software Testing

**Course:** 192-211 Automated Software Testing  
**University:** Siam University  
**Program:** International Information Technology  
**Semester:** 1/2026

This repository contains my weekly coursework, in-class exercises, testing labs, and take-home assignments for the Automated Software Testing course.

Throughout the course, I practiced writing automated tests, designing effective test cases, managing test data, isolating dependencies, and evaluating test quality using Python and pytest.

## Table of Contents

- [Repository Structure](#repository-structure)
- [Weekly Coursework](#weekly-coursework)
- [Environment Setup](#environment-setup)
- [Running the Tests](#running-the-tests)
- [Running Coverage Reports](#running-coverage-reports)
- [Pytest Configuration](#pytest-configuration)
- [Technologies and Tools](#technologies-and-tools)

---

## Repository Structure

```text
st211-quizzes-6705142009/
├── README.md
├── requirements.txt
├── pytest.ini
├── .gitignore
└── weeks/
    ├── week_01/
    ├── week_02/
    ├── week_03/
    ├── week_04/
    ├── week_05/
    ├── week_06/
    ├── week_07/
    ├── week_08/
    └── week_09/
```

The repository is organized by week to make coursework and learning progress easy to follow.

| File or Directory | Description |
|---|---|
| `weeks/` | Weekly coursework and testing exercises |
| `in_class/` | Exercises and labs completed during class |
| `take_home/` | Take-home assignments, when applicable |
| `README.md` | Repository overview and execution instructions |
| Weekly `README.md` | Summary of each week's activities and learning outcomes |
| `requirements.txt` | Required Python packages |
| `pytest.ini` | Shared pytest configuration and marker definitions |
| `.gitignore` | Excludes virtual environments, caches, and generated files |

---

## Weekly Coursework

| Week | Topic | Main Concepts |
|---|---|---|
| [Week 01](weeks/week_01/) | Testing Fundamentals | Assertions, pytest basics, Roman numerals |
| [Week 02](weeks/week_02/) | Writing Effective Test Cases | AAA pattern, boundaries, test independence |
| [Week 03](weeks/week_03/) | Assertions and Test Organization | Collections, floating-point values, validation |
| [Week 04](weeks/week_04/) | Fixtures and Markers | Fixtures, custom markers, skip, xfail |
| [Week 05](weeks/week_05/) | Parameterized Testing | Parameterization, custom IDs, input combinations |
| [Week 06](weeks/week_06/) | Data-Driven Testing | CSV, JSON, parameterized fixtures, patching |
| [Week 07](weeks/week_07/) | Mock Objects | Mock, return_value, side_effect |
| [Week 08](weeks/week_08/) | Mocking and Patching | Dependency isolation, patching, call verification |
| [Week 09](weeks/week_09/) | Code Coverage | Line coverage, branch coverage, test quality |

### [Week 01 — Testing Fundamentals](weeks/week_01/)

- Setting up a Python virtual environment and pytest
- Writing basic automated test functions
- Using assertions to compare expected and actual results
- Understanding passed and failed test results
- Practicing string operations and number processing
- Implementing and testing Roman numeral conversion

**Exercises**

- [String Utilities](weeks/week_01/in_class/string_utils.py)
- [Number Finder](weeks/week_01/in_class/number_finder.py)
- [Basic Testing Lab](weeks/week_01/in_class/testing_lab/)
- [Roman Numerals Assignment](weeks/week_01/take_home/roman_numerals/)

### [Week 02 — Writing Effective Test Cases](weeks/week_02/)

- Applying the Arrange-Act-Assert (AAA) pattern
- Writing clear and meaningful test cases
- Comparing dependent and independent tests
- Understanding shared state and test isolation
- Testing boundary values and invalid inputs
- Handling expected exceptions with `pytest.raises()`

**Exercises**

- [Test Case Lab](weeks/week_02/in_class/testcase_lab/)
- Bank account operations
- Grade calculation and boundary testing
- Dependent and independent test comparisons

### [Week 03 — Assertions and Test Organization](weeks/week_03/)

- Testing lists, dictionaries, and sets
- Comparing floating-point values using `pytest.approx()`
- Writing positive and negative test cases
- Testing email and age validation
- Organizing related tests using test classes
- Testing shopping cart behavior

**Exercises**

- [Assertion Examples](weeks/week_03/in_class/assertion_examples/)
- [Validation Lab](weeks/week_03/in_class/validation_lab/)
- [Shopping Cart Lab](weeks/week_03/in_class/shopping_cart_lab/)

### [Week 04 — Pytest Fixtures and Markers](weeks/week_04/)

- Creating reusable fixtures using `@pytest.fixture`
- Reducing repeated test setup code
- Maintaining test independence
- Registering custom markers in `pytest.ini`
- Selecting tests using the `-m` option
- Using `skip`, `skipif`, and `xfail`
- Understanding XFAIL and XPASS results
- Using `--strict-markers` to detect unregistered markers

**Exercises**

- [Fixture Lab](weeks/week_04/in_class/fixture-lab/)
- [Marker Lab](weeks/week_04/in_class/marker-lab/)
- [Strict Marker Demonstration](weeks/week_04/in_class/marker-lab/strict_marker_demo.py)

### [Week 05 — Parameterized and Data-Driven Testing](weeks/week_05/)

- Using `@pytest.mark.parametrize`
- Running the same test with multiple input values
- Parameterizing multiple arguments
- Testing valid and invalid input combinations
- Comparing default and custom parameter IDs
- Using `pytest.param()` for individual test cases
- Applying marks to specific parameter cases
- Stacking parameterization decorators

**Exercises**

- [Parameterization Lab](weeks/week_05/in_class/parameterization_lab/)
- Even and odd number testing
- Factorial testing
- Discount calculations and exception handling
- Custom parameter IDs and parameter-specific marks

### [Week 06 — Data-Driven Testing and Parameterized Fixtures](weeks/week_06/)

- Loading external test data from CSV and JSON files
- Separating test data from test logic
- Using external data with parameterized tests
- Creating parameterized fixtures using `params`
- Accessing fixture parameters through `request.param`
- Managing fixture setup and teardown using `yield`
- Introduction to mocking unpredictable dependencies
- Using `patch()` to control return values

**Exercises**

- [Data-Driven Lab](weeks/week_06/in_class/data_driven_lab/)
- [Parameterized Fixture Lab](weeks/week_06/in_class/parameterized_fixture_lab/)
- [Mock Introduction Lab](weeks/week_06/in_class/mock_intro_lab/)

### [Week 07 — Mock Objects and Side Effects](weeks/week_07/)

- Creating mock objects using `unittest.mock.Mock`
- Understanding default mock behavior
- Configuring fixed results using `return_value`
- Exploring different behaviors using `side_effect`
- Simulating exceptions
- Comparing fixed and dynamic mock behavior
- Observing how mock configuration affects test results

**Exercises**

- [Mock Objects Lab](weeks/week_07/in_class/mock_objects_lab/)
- Mock basics
- Fixed return values
- List-based behavior
- Function-based behavior
- Exception simulation
- Mock behavior comparison

### [Week 08 — Mocking and Patching](weeks/week_08/)

- Isolating dependencies using mock objects
- Using `patch()` as a context manager
- Using `@patch` as a decorator
- Controlling dependency return values
- Simulating multiple return values using `side_effect`
- Verifying mock calls using `assert_called()`
- Verifying exact call counts using `assert_called_once()`
- Testing application behavior without accessing external services

**Exercises**

- [Mocking and Patching Lab](weeks/week_08/in_class/mocking_and_patching_lab/)
- Payment gateway mocking
- Email notification mocking
- Weather and date function patching
- Multiple return values
- Mock call verification

### [Week 09 — Code Coverage and Branch Coverage](weeks/week_09/)

- Measuring code coverage using `pytest-cov`
- Understanding line and branch coverage
- Identifying untested statements and decision paths
- Comparing smaller and more complete test suites
- Testing normal and exceptional behavior
- Generating terminal and HTML coverage reports
- Understanding the limitations of coverage percentages

**Exercises**

- [Coverage Lab](weeks/week_09/in_class/coverage-lab/)
- Access control testing
- Shipping cost calculations
- Express shipping and heavy-item surcharges
- Invalid weight handling
- Free-shipping eligibility

---

## Environment Setup

The coursework uses a Python virtual environment to keep project dependencies isolated.

### 1. Create a Virtual Environment

Run the following command from the repository root.

```bash
python -m venv .venv
```

### 2. Activate the Virtual Environment

#### Windows PowerShell

```powershell
.\.venv\Scripts\Activate.ps1
```

#### Windows Command Prompt

```cmd
.venv\Scripts\activate.bat
```

#### macOS / Linux

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Verify the Installation

```bash
python -m pytest --version
```

### 5. Deactivate the Environment

```bash
deactivate
```

The virtual environment is excluded from version control and can be recreated using `requirements.txt`.

---

## Running the Tests

Run the following commands from the repository root with the virtual environment activated.

### Run All Discovered Tests

```bash
python -m pytest
```

### Run Tests with Detailed Output

```bash
python -m pytest -v
```

### Run a Specific Week

```bash
python -m pytest weeks/week_08
```

### Run a Specific Lab

```bash
python -m pytest weeks/week_05/in_class/parameterization_lab
```

### Run a Specific Test File

```bash
python -m pytest weeks/week_08/in_class/mocking_and_patching_lab/test_payment.py
```

### Run Tests by Keyword

```bash
python -m pytest -k "discount"
```

### Run Tests with Markers

| Command | Description |
|---|---|
| `python -m pytest -m smoke` | Run smoke tests |
| `python -m pytest -m slow` | Run slow tests |
| `python -m pytest -m regression` | Run regression tests |
| `python -m pytest -m "not slow"` | Exclude slow tests |
| `python -m pytest -m "smoke or regression"` | Run smoke or regression tests |
| `python -m pytest --markers` | Display available markers |

### Notes on Test Results

Some exercises demonstrate different testing behaviors and failure scenarios.

| Result | Meaning |
|---|---|
| PASSED | The test completed successfully |
| FAILED | The test did not meet its expected result |
| SKIPPED | The test was intentionally skipped |
| XFAIL | The test failed as expected |
| XPASS | A test expected to fail passed unexpectedly |
| ERROR | An error occurred during collection, setup, or teardown |

Week 04 includes a strict-marker demonstration that intentionally uses an unregistered marker. It is excluded from normal test discovery and can be executed separately.

```bash
python -m pytest weeks/week_04/in_class/marker-lab/strict_marker_demo.py
```

Week 07 contains experimental mock exercises with mismatched return values and an uncaught exception. These currently produce ordinary test failures.

Weeks 06 and 08 contain separate weather modules with the same module name. Running these weeks individually avoids potential import conflicts when reviewing the exercises.

---

## Running Coverage Reports

The Week 09 exercises use `pytest-cov` to measure test coverage.

### Line Coverage

```bash
python -m pytest weeks/week_09 --cov=shipping --cov=access
```

### Branch Coverage

```bash
python -m pytest weeks/week_09 --cov=shipping --cov=access --cov-branch
```

### Display Missing Lines and Branches

```bash
python -m pytest weeks/week_09 --cov=shipping --cov=access --cov-branch --cov-report=term-missing
```

### Generate an HTML Coverage Report

```bash
python -m pytest weeks/week_09 --cov=shipping --cov=access --cov-branch --cov-report=html
```

After generating the report, open `htmlcov/index.html` in a browser.

Coverage reports help identify untested parts of the implementation. Even 100% line or branch coverage does not guarantee that every input combination or possible behavior has been tested.

---

## Pytest Configuration

The repository uses a shared [pytest.ini](pytest.ini) configuration file.

```ini
[pytest]
testpaths = weeks
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts = -ra -v --tb=short --strict-markers

markers =
    smoke: critical path tests
    slow: tests that take a long time
    regression: tests for previously fixed bugs
```

### Custom Markers

| Marker | Purpose |
|---|---|
| `smoke` | Tests for critical functionality |
| `slow` | Tests that take longer to execute |
| `regression` | Tests that verify previously fixed behavior |

### Configuration Options

| Option | Purpose |
|---|---|
| `-ra` | Display a summary of non-passing outcomes |
| `-v` | Display detailed test results |
| `--tb=short` | Display shorter failure tracebacks |
| `--strict-markers` | Reject unregistered custom markers |

---

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Python 3.13 | Programming language |
| pytest 9.1.1 | Automated testing framework |
| pytest-cov | Code and branch coverage measurement |
| unittest.mock | Mock objects and dependency patching |
| CSV and JSON | External test data |
| Git | Version control |
| GitHub | Repository hosting and coursework tracking |
| Visual Studio Code | Development environment |

---

## Version Control

The repository uses Git to track weekly coursework and changes throughout the semester.

Each weekly folder contains the relevant source code, test files, supporting test data, and learning summaries.

Generated files are excluded through `.gitignore`, including:

- Virtual environments
- Python bytecode and cache files
- Pytest cache files
- Coverage data files
- Generated HTML coverage reports

---

## Learning Outcomes

Through these exercises, I developed practical experience in:

- Designing clear and maintainable automated test cases.
- Applying boundary-value and exception testing.
- Creating reusable fixtures and independent tests.
- Using parameterization to reduce duplicated test code.
- Managing external test data.
- Isolating dependencies through mocking and patching.
- Verifying interactions between components.
- Measuring code coverage and identifying gaps in test suites.
- Organizing and maintaining coursework using version control.