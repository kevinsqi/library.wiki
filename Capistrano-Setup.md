```
gem 'capistrano'
gem 'capistrano-bundler'
gem 'capistrano-passenger'
gem 'capistrano-rails'
gem 'capistrano-rvm'

bundle install
cap install
```

Modify configs (see existing examples in apps):

```
Capfile
config/deploy.rb
config/deploy/production.rb
```

### Remote machine setup

* Clone git repo
* Execute cap production deploy to create directories
* Add /shared/.env with production database password
* Run cap production deploy again

### OLD

```
    - setup database.yml
      - http://stackoverflow.com/a/9686757/341512
      - on LOCAL
        - scp config/database.yml user@my_server.com:path_to_rails_app/shared/config/database.yml
          - can use ssh aliases (linode:path_to_rails_app/...)
        - scp config/database.yml user@my_server.com:path_to_rails_app/config/database.yml
          - (used later for rake db:create:all)
    - bundle install
  - setup db
    - create postgres user with password (see previous createuser command)
    - create database
      - rake db:create:all
  - update nginx config
    - sudo /etc/init.d/nginx reload
```

