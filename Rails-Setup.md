### Referenes

* http://www.smashingmagazine.com/2011/06/21/set-up-an-ubuntu-local-development-machine-for-ruby-on-rails/

### Prerequisites

Install rvm from https://rvm.io, then:

```bash
rvm install 2.1.5
```

Install postgres:

```bash
sudo apt-get install postgresql libpq-dev
```

Rails 4 requires a javascript runtime:

```bash
sudo apt-get install nodejs
```

### Clone git repo

Create project in github/bitbucket, and then clone it:

```bash
git clone git@github.com:iqnivek/REPOSITORY_NAME.git
cd REPOSITORY_NAME
```

### Create gemset with rvm

```bash
rvm --ruby-version --create use 2.1.5@REPOSITORY_NAME
git add .
git commit -am "Add ruby-version and gemset"
gem install bundler
gem install rails  # if you want a new version of rails
```

### Create rails project with rspec and postgres

```bash
cd ..
rvm use 2.1.5@REPOSITORY_NAME
rails new REPOSITORY_NAME -T -d postgresql
cd REPOSITORY_NAME

git add .
git commit -m "Initialize rails project"
```

### Configure database

[[Configure postgres|postgres-configuration]]

Create database:

```bash
rake db:create
rake db:migrate
git add db/schema.rb
git commit -m "Add schema.rb"
```

Test that you can boot rails server:

```bash
rails s
```

### Optional post-install setup

Install rspec:

```
# Add gem 'rspec-rails' to Gemfile
bundle install
rails g rspec:install
```

Install utility gems:

```
gem 'dotenv-rails'
gem 'pry'
gem 'thin'
bundle install
```

Install foundation:

```
gem 'foundation-rails'
bundle install
rails g foundation:install
```
[(see reference)](https://github.com/zurb/foundation-rails)


### [[Setup capistrano deployment|Capistrano-Setup]]


### Create a static landing page (outdated?)

See http://stackoverflow.com/a/11003820/341512

```
# initial controller
rails generate controller Pages index
git add *
git commit -am "Add scaffolded PagesController"
```

```
# homepage
git rm public/index.html
# TODO add root :to => 'pages#index' to config/routes.rb
git commit -am "Make pages#index homepage"
```
