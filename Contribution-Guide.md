## Introduction
Thank you for taking an interest in contributing! Devious-WinRM is a passion project written in my free time, so any help is greatly appreciated :)

## Contributing
New features and additions should be created in their own branch and should limit the amount of code impacted (i.e. a new command should not touch the main program loop in `app.py). If new non-Python files are added, make sure properly stored in the package. As of writing, all `.py`, `.ps1`, and `.ps1.template` files are included. More extensions can be added in `pyproject.toml`.

Please make sure before submitting a PR that all linting checks pass. Devious-WinRM uses [ruff](https://docs.astral.sh/ruff/) with its configuration stored in `pyproject.toml`

## Testing
Currently, Devious-WinRM does not have a full test suite. When it does, contributions will be ran against it before being merged to ensure no broken functionality. In the meantime, new features should be tested to the best of ones ability. Good things to try are funky user inputs (especially with ``:' "`*)(#`` characters), different operating systems, and anything else you can think of.