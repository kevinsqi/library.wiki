# General VPS setup

### Create a user, setup SSH, and disable root access

https://library.linode.com/securing-your-server

### Install applications

```bash
sudo apt-get update
sudo apt-get install vim git
```

### Setup dotfiles

https://github.com/iqnivek/dotfiles



### Setup config files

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

# in local:
cd <repo_path>
rvm --ruby-version --create use <ruby version>@<repo_name>
bundle install

# in remote:
# edit nginx.conf to use new passenger_root and passenger_ruby
cd repo_path/current
bundle install
```

Troubleshooting: finding the passenger/nginx error log: http://stackoverflow.com/a/27405591/341512

Cleaning up old rvm rubies:

```
rvm uninstall <old ruby version>
rvm cleanup all
```

### Using rails console on remote

```
cd <repo_path>/current
bundle exec rails console production
```