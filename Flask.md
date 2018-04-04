## Tips

* SQLAlchemy - ondelete cascade https://stackoverflow.com/a/38770040/341512
* SQLAlchemy - tell if an object has been committed or not: `from sqlalchemy import inspect` and `inspect(obj).persistent`
* With python3, use `print(..., flush=True)` if print statements aren't being flushed to server logs
* jinja if after statement syntax: `{{ 'some-value' if condition }}`
* Print debugging works, use [vars(obj)](https://docs.python.org/2/library/functions.html#vars) to inspect an object. Can format bigger dicts with [json.dumps](https://docs.python.org/2/library/json.html)

## Learning

* SQLAlchemy: http://docs.sqlalchemy.org/en/latest/orm/tutorial.html
* SQLAlchemy ORM: https://auth0.com/blog/sqlalchemy-orm-tutorial-for-python-developers/
* [microblog tutorial](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world)