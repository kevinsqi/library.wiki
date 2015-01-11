## Upgrading ruby with an rvm/passenger/nginx deployment

https://www.phusionpassenger.com/documentation/Users%20guide%20Nginx.html#rubygems_generic_install

```
gem install passenger
rvmsudo passenger-install-nginx-module
```

Troubleshooting: finding the passenger/nginx error log: http://stackoverflow.com/a/27405591/341512