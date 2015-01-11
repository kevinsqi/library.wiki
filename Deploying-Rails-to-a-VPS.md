## Upgrading ruby with an rvm/passenger/nginx deployment

https://www.phusionpassenger.com/documentation/Users%20guide%20Nginx.html#rubygems_generic_install

```
rvm install <ruby version>
rvm --default use <ruby version>
rvm use <ruby version>

gem install passenger
rvmsudo passenger-install-nginx-module

# edit nginx.conf to use new passenger_root and passenger_ruby
# go to repo_path/current and run bundle install
```

Troubleshooting: finding the passenger/nginx error log: http://stackoverflow.com/a/27405591/341512