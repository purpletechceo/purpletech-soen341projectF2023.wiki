![](https://github.com/purpletechceo/purpletech-soen341projectF2023/blob/main/Wiki/Continuous%20Integration.png)

### Elements of the GitHub Actions Workflow Configuration:

#### 1. Workflow Name:
```yaml
name: CI
```
This defines the name of the GitHub Actions workflow. It's a human-readable identifier for your workflow.

#### 2. Trigger Events:
```yaml
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
```
This section specifies the events that trigger the workflow. In this case, the workflow is triggered on pushes and pull requests to the "main" branch. When these events occur, GitHub Actions will start running the defined jobs.

#### 3. Jobs:
```yaml
jobs:
  pre-hook:
    ...
  continuous-integration:
    ...
```
Jobs are the individual units of work within a GitHub Actions workflow. Each job represents a specific task that you want to perform. In this configuration, there are two jobs: "pre-hook" and "continuous-integration."

#### 4. Job Configuration:
Each job includes the following elements:

- `runs-on`:
  ```yaml
  runs-on: windows-latest
  ```
  Specifies the operating system on which the job will run. In this example, both jobs run on `windows-latest`, which means they execute on a Windows runner.

- `strategy` (for matrix builds):
  ```yaml
  strategy:
    matrix:
      os: [ubuntu-latest, macos-latest, windows-latest]
  ```
  When you want a job to run on multiple platforms (in this case, Linux, macOS, and Windows), you can define a matrix of configurations using `strategy`. It allows you to run the same job on different environments.

#### 5. Job Steps:
Each job consists of a series of steps that define the tasks to be executed. Steps are executed sequentially.

##### - Checkout code (used in continuous-integration job):
```yaml
- name: Checkout code
  uses: actions/checkout@v2
```
This step checks out the source code of your repository into the runner's workspace. It's often used to make the code available for further processing in the job.

##### - Update pip (used in continuous-integration job):
```yaml
- name: Update pip
  run: python -m pip install --upgrade pip
```
This step updates the Python package manager, `pip`, to the latest version.

##### - Install dependencies:
```yaml
- name: Install dependencies
  run: pip install -r requirements.txt
```
This step installs project dependencies listed in the "requirements.txt" file using `pip install`. The `requirements.txt` file should contain a list of Python packages and their versions.

##### - Install pytest (used in pre-hook job):
```yaml
- name: Install pytest
  run: pip install pytest
```
In the "pre-hook" job, this step installs the `pytest` testing framework.

##### - Run pytest on the test files (used in both jobs):
```yaml
- name: Run pytest on the contents of the tests folder
  run: pytest "sprint-4/tests/"
```
This step executes the `pytest` command on the test files located in the "sprint-4/tests/" directory. It runs your unit tests to ensure that your code behaves as expected.

### Difference Between "Pre-Hook" and "Continuous Integration":

- **Pre-Hook Job**: The "pre-hook" job is designed to run tests before any other CI tasks. It's often used to quickly verify that the codebase is in a working state before running more time-consuming CI tasks. In this configuration, it installs project dependencies, including `pytest`, and then runs the tests.

- **Continuous Integration (CI) Job**: The "continuous-integration" job is responsible for the main CI tasks. It typically includes steps like checking out the code, updating dependencies, and performing various build, test, and deployment tasks. In this configuration, it updates `pip`, installs project dependencies, and performs additional CI steps.

### Why Running Tests Before CI Is Important:

Running tests before the main CI tasks have several benefits:

1. **Fast Feedback**: Running tests early in the workflow provides quick feedback to developers. If tests fail, developers can address issues promptly, reducing the time wasted on subsequent CI tasks.

2. **Isolation of Issues**: Detecting and fixing issues early ensures that the codebase is in a stable state before it undergoes more complex CI processes. This isolates problems and prevents them from cascading into other parts of the workflow.

3. **Efficient Resource Usage**: Running tests on an unstable codebase can waste resources and time. Running tests first can save resources by avoiding unnecessary CI steps when the code is known to be broken.

4. **Improved Workflow Efficiency**: By identifying and addressing issues at the earliest stage possible, the workflow becomes more efficient and less error-prone.

In summary, running tests before CI is a best practice to ensure code quality and efficiency in the development process. It allows you to catch and fix issues early, leading to more reliable and faster workflows.