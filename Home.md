# Welcome to the stonks-o-fetcher wiki!

This wiki is meant as a placeholder documentation for developing the project, contributing
with new modules and components and such.

It's mainly aimed to be in sync with the `develop` branch, so if things don't match
up with master that's the case and I'm probably undergoing some refactoring.

> This project is still under initial development and prone to major changes
> until it reaches it's version 1.0.0.

If you plan on trying to use it as dependecy take a look on [using as library](./using-as-library)

If you want to contribute follow the getting started below, then explore the rest
of the wiki


## Getting started

1. fork and clone the repo
2. setup your virtualenv of choice with `python 3`
3. install dependencies with ``pip install -r requirements.txt`
4. If you are using VS Code you can setup tests in your `.vscode/settings.json`.
An example configuration is below.
5. branch out your `feature/<feature-name>` from the `develop` branch
6. When done working sync your `develop` branch, resolve any conflicts (or ask for help)
7. Open a pull request directed toward my `develop` branch.

> As the repository is set up it has a pre-push hook that will abort if tests are
> not succeding

## Example of .vscode/settings.json
I'm currently working with this configuration that allows me to have coverage.
For some reasons I can't manage to launch individual tests with this.

```json
{
  "python.pythonPath": "PATH_TO_YOUR_VENV_PYTHON_EXECUTABLE",
  "python.testing.pytestPath": "pytest",
  "python.testing.cwd": "tests",
  "python.testing.pytestArgs": [
    "--collect-only",
    "--cov-report",
    "term-missing",
    "--cov-config",
    ".coveragerc",
    "--cov=stonks",
    "--no-cov-on-fail"
  ],
  "python.testing.nosetestsEnabled": false,
  "python.testing.pytestEnabled": true
}
```
