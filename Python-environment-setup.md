# pyenv

Home page: https://github.com/pyenv/pyenv

## Installation

```shell
$ brew update
$ brew install pyenv
```

Then edit your `~/.bash_profile` and add this to the end:

```shell
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
```

## Local examples

See https://github.com/amino-data/product-simulations#dev-environment-setup for how we use pyenv to install a specific version of Python for our product-simulations code.

# virtualenv

Further reading:

- http://docs.python-guide.org/en/latest/dev/virtualenvs/

# pipenv

Home page: https://pipenv.readthedocs.io/en/latest/

## Installation

```shell
$ pip install pipenv
```

## Workflow examples

Create a virtualenv:

```shell
$ pipenv --three  # ...or `--two` or `--python=3.6.4`
```

Run one command inside the virtualenv:

```shell
$ pipenv run do_something
```

Get a shell prompt inside the virtualenv:

```shell
$ pipenv shell
$ which python  # Shows the virtualenv's Python interpreter
/Users/kirk/.local/share/virtualenvs/kirk-jwMKxQyj/bin/python
```

Install a package into the virtualenv with pip, then add it to Pipfile and Pipfile.lock:

```shell
$ pipenv install requests  # ...or `install requests==2.18.0`
```

Install all the depencencies listed in Pipfile and Pipfile.lock:

```shell
$ pipenv install   # ...or `install --dev` to include dev packages, too
```

Wipe the virtualenv from your system:

```shell
$ pipenv --rm
```