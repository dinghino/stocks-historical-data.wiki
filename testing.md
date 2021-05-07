# Testing and helpers

We like testing. It helps prevent future issues. I try to have ~100% coverage whenever possible
and skip only redundant tests or `if` statements missing `else` or particular cases.

If you want to contribute with new components and modules please, please setup some testing
and try to cover most cases. Considering that most of the work is done through the
base classes it should be pretty quick to do, only needing to test specific functionalities.

> This page is under development since I'm planning on refactoring ALL utility modules
> and move/rename stuff around.

## Pushing without tests
Nope.

As the repository is set up it has a pre-push hook that will abort if tests are
not succeding, so you have to either remove the tests - also nope, please - or
fix them.

There is no check on coverage though, so you may push and ask for help if needed.

## Manually launching tests
Testing is done, as you may have noticed, with `pytest` and `coverage.py` with
`py-cov` addon. You can refer to their documentation for more options, but:

From the project root you can simply do
```bash
pytest
```
To have a coverage feedback you can also do to output directly in the terminal.
```bash
coverage run -m pytest -v && coverage report -m
```

# #Decorators
While still a mess there are a bunch of decorators available in the `tests.utils.decorators`
class, that I'll probably move later in a proper separate module.

These are mainly to setup individual components, handle the manager or fake responses to
`requests`.
They should be already set to go for most needs but the `responses` one relies on some
static data, either on file or on constant values.

## Delete your outputs
If you want to test a new output method - or for any reason you have to write something on file
Remember to use the `tests.utils.decorators.delete_file` decorator to cleanup after each test
is done. Not doing so will either break some other tests that rely on empty folders or break
your testing when the writer doesn't work but the file is there.
