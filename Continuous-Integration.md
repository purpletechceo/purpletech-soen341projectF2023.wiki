![](https://github.com/purpletechceo/purpletech-soen341projectF2023/blob/main/Wiki/Wiki%Continouos%20Integration.png)


# Linting
The first step involves linting—running a program, called a linter, to analyze code for potential errors. 

## Flake 8
flake8 is used to check if code conforms to the standard Python coding style. 

# Unit Testing 
The second step is unit testing. A unit test is designed to check a single function, or unit, of code. Python comes with a standard unit testing library, but other libraries exist and are very popular. 

## Pytest
A standard practice that goes hand in hand with testing is calculating code coverage. Code coverage is the percentage of source code that is covered by the tests. pytest has an extension, pytest-cov, that helps you understand your code coverage.

# Installation
Run the following commands on the terminal:

`pip install flake8`

`pip install pytest`

`pip install pytest-cov`

# Requirements
As these are external packages, these dependencies should be included in the requirements.txt file. 

`pip freeze > requirements.txt`

# Statistics
`flake8 --statistics`
