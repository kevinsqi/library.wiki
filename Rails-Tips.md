* Use `each_with_object { |elem, hsh| }` instead of `inject({}) { |hsh, elem| }` - better way, don't have to return hsh in the block
* Start binding.pry session on error - `bundle exec rescue rails server`
* List of routes in rails app - http://localhost:3000/rails/info/routes
* In concerns/presenters, using rails URL helpers: `Rails.application.routes.url_helpers.users_path(id: 6)`
* Use pry-backtrace in binding.pry session to get stacktrace
* Getting javascript error messages from capybara integration tests: use `page.driver.error_messages`
* [List of valid migration methods](http://edgeguides.rubyonrails.org/active_record_migrations.html#using-the-change-method) which can be used in `def change`
* Use `.where("user_id = :user_id", user_id: 12)` syntax instead of `?` syntax
* Debugging `Capybara::Webkit::InvalidResponseError` (and other JS errors): put a binding.pry and visit page.current_url (???)
* Tracking down metaprogrammed methods: `obj.method(:some_method_name).source_location`
  * pry: `show-source`
* Making transactional update to multiple models in a controller: wrap in a begin block and rescue on ActiveRecord::RecordInvalid, add transaction in the begin
* Declare `inverse_of` for nested attributes associations
* Declarative frontend, e.g. for users logged-in vs not logged in: use data attributes for alternatives and render with JS
* Copy raw SQL to rails dbconsole, add EXPLAIN ANALYZE in front, then paste result to http://explain.depesz.com
* [binding.pry](https://github.com/pry/pry) in Rails code and tests
* Timecop for changing time while testing
* gem to split stylesheet into 2 parts for IE8
* progress_bar for rake tasks
* [paper_trail](https://github.com/airblade/paper_trail) for versioning model data, and tracking metadata/source of changes
* presenters that store cache keys
* can use nested layouts, `content_for`
* pluck(:attribute)
* Use `Rails.cache.clear` in staging envs to refresh view caching
* Use [object.presence](http://apidock.com/rails/Object/presence) instead of `object.present? ? object : nil`
* `rails dbconsole` to drop into a psql console
* Add an explanatory string as last argument to `assert` statements in Test::Unit

### Resque

* `Resque.info`, `Resque.queues`, `Resque.peek('queue_name', start, count)`
* Running jobs with `rake resque:work QUEUE='*'`
* Clearing queues http://stackoverflow.com/questions/5880962/how-to-destroy-jobs-enqueued-by-resque-workers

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