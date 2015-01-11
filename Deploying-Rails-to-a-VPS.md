### Setting up config files

```
cd ~
git clone git@bitbucket.org:iqnivek/configs.git
sudo rm /opt/nginx/conf/nginx.conf
sudo ln -s configs/nginx.conf /opt/nginx/conf/nginx.conf

# shortcuts
ln -s /opt/nginx/conf/nginx.conf ~/nginx.conf
ln -s /etc/postgresql/9.1/main/pg_hba.conf ~/pg_hba.conf
```

### Upgrading ruby with an rvm/passenger/nginx deployment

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