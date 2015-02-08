### Setup pg_hba.conf

[Setup pg_hba.conf as described here.](http://stackoverflow.com/questions/5817301/rake-dbcreate-fails-authentication-problem-with-postgresql-8-4)

### Configure database.yml (no longer needed in Rails 4+)

```bash
echo "config/database.yml" >> .gitignore
git mv config/database.yml config/database.yml.template
cp config/database.yml.template config/database.yml
git commit -am "Move database.yml to database.yml.template and add database.yml to .gitignore" # enter correct username/password in database.yml
```

Edit config/database.yml - add `username: REPOSITORY_NAME` and `password` to defaults.

### Create new role for app (optional)

Create new user with password prompt, allow creating databases, no superuser, no role creation:

```bash
sudo -u postgres createuser -P -d -R -S <username>
```