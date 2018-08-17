## Python

* Use `pytest --tb=native` to avoid huge pytest output dumps, and `pytest -x` to go one at a time
* Unicode and encoding reference https://docs.python.org/3/howto/unicode.html
* Use namedtuple
* Patching decorators: http://alexmarandon.com/articles/python_mock_gotchas/#patching-decorators
* Virtual environment setup: https://github.com/iqnivek/library/wiki/Python-environment-setup
* Sharing test fixtures across test directories: https://gist.github.com/peterhurford/09f7dcda0ab04b95c026c60fa49c2a68
* Data structures: `from typing import namedtuple`, `from enum import Enum`
* pytest replacement for setup/teardown with fixtures: https://stackoverflow.com/a/39401087/341512
* Request sessions for TCP connection pooling: http://docs.python-requests.org/en/master/user/advanced/
* Python test discovery (`*_test`, `test_*`, etc): https://docs.pytest.org/en/latest/goodpractices.html#test-discovery
* Use unittest.mock.PropertyMock to mock class @property methods https://docs.python.org/3/library/unittest.mock.html#unittest.mock.PropertyMock
* Getting stacktrace from exception: http://stackoverflow.com/a/4564595/341512
* Use `attr.asdict(classInstance)` to convert class properties to a dict
* Use `nosetests --nocapture` to have print statements printed out immediately in tests
* `@mock.patch('www.features.whatever', return_value=TEST_CODES)` shorthand
* use @property decorator to cache instance method computations on classes
* generator expressions - `(x*2 for x in range(256))`
* collections.namedtuple
* Set declaration: like dict but without values, `{ 'abc', 'def', 'ghi' }`
* Creating a new dict with d2 extending d1: `dict(d1, **d2)`
* [args and kwargs](http://stackoverflow.com/questions/3394835/args-and-kwargs)
* [Python gotchas](http://docs.python-guide.org/en/latest/writing/gotchas/)
  * Use `functools.partial` when iteratively generating functions
* [Decorator basics](https://realpython.com/blog/python/primer-on-python-decorators/) and [advanced usage](http://stackoverflow.com/a/1594484/341512)

## Virtual environment setup

http://docs.python-guide.org/en/latest/dev/virtualenvs/
https://realpython.com/blog/python/python-virtual-environments-a-primer/

## Utilities

```python
def flatten_list(list_of_lists) -> List[any]:
    """Given a list of nested lists, returns a flattened list (one level of flattening).
    Example: flatten_list([[1, 2], [3]]) => [1, 2, 3]
    """
    return list(itertools.chain.from_iterable(list_of_lists))
```