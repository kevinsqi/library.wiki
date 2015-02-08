### Miscellaneous

* `rails dbconsole` to drop into a psql console

### Upgrading from Rails 3 to Rails 4

* http://railscasts.com/episodes/415-upgrading-to-rails-4?view=asciicast

### Getting a new project started fast

* Use SQLite, no need to configure database/postgres roles (or use default postgres role initially?)

### Constructing parameters in controller tests

Arrays: 

```
put :update, post_ids: [123, 124]
=> post_ids[]=123&post_ids=124
```

Nested arrays:

```
put :update, comment_ids: {'123' => [4120, 4121]}
=> comment_ids[123]=4120&comment_ids[123]=4121
```