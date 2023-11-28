![](https://github.com/purpletechceo/purpletech-soen341projectF2023/blob/main/Wiki/Continuous%20Integration.png)

Without a doubt, instead of deleting the default content in the workflow file, it's better to adjust it to match the desired configuration. Here's how you can adjust the default content in the workflow file accordingly:

### Step 1: Navigate to the desired GitHub Repository
   
   Open your GitHub repository where you want to set up the CI workflow.

### Step 2: Access the Actions Tab
   
   Click on the "Actions" tab at the top of your repository to access GitHub Actions.

### Step 3: Create a New Workflow

   Click on the "New workflow" button to create a new workflow for your repository.

### Step 4: Select a Template or Start From Scratch

   You can either select a template that matches your project's technology stack or start from scratch. 

### Step 5: Name Workflow

   In the code editor, you can specify a name for your workflow. For example, you can name it "CI" which stands for Continuous Integration.

### Step 6: Adjust the Default Content

   Instead of deleting the default content, you can adjust it according to your requirements. 

```yaml
name: CI

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: 3.8

      - name: Install dependencies
        run: |
          pip install -r requirements.txt

      - name: Run tests
        run: |
          pytest tests/
```

In this adjusted configuration:

- The workflow is triggered on `push` events to the `main` branch.

- There is one job named `build` that runs on the `ubuntu-latest` operating system. You can change the operating system to a different one if needed.

- The steps include checking out the code, setting up Python 3.8, installing project dependencies from `requirements.txt`, and running tests using `pytest` on a `tests/` directory. You can customize these steps to match your project's structure and requirements.

### Step 7: Commit the Workflow File

   After adjusting the content, click the "Start commit" button, add a commit message (e.g., "Add CI workflow"), and then click the "Commit new file" button.

### Step 8: GitHub Actions Workflow Execution

   GitHub Actions will automatically detect the new workflow file and start executing the workflow whenever there is a push event to the `main` branch.

By adjusting the default content instead of deleting it, you can start with a template that sets up some basic actions and then tailor it to your specific project needs.