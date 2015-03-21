### Miscellaneous

* Use [object.presence](http://apidock.com/rails/Object/presence) instead of `object.present? ? object : nil`
* `rails dbconsole` to drop into a psql console
* add an explanatory string as last argument to `assert` statements in Test::Unit

### Upgrading from Rails 3 to Rails 4

* http://railscasts.com/episodes/415-upgrading-to-rails-4?view=asciicast

Secret key stuff:

* Install dotenv
* Add .env to linked_files in capistrano
* Generate secret_key_base for production: http://stackoverflow.com/a/26172408/341512

dotenv production setup:

```
set :linked_files, %w{config/database.yml .env}
# on production, add /shared/.env
```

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

### Ordering by count

```
objs = ModelName
        .select('count(distinct user_id) as cnt')
        .group('some_property')
        .order('count(distinct user_id) desc')

# objs will have cnt property
```