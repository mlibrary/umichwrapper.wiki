1. Create new rails project and change directory into it.
  1. `mkdir <project_name>`
  2. `cd <project_name>`
  3. `bundle init`
  4. `echo "gem 'rails'" >> Gemfile`
  5. `bundle install --path=.bundle`
  6. `bundle exec rails new . -m https://raw.githubusercontent.com/mlibrary/rails-templates/master/hydra.rb`  Select 'y' when prompted to overwrite your Gemfile
7. Configure solr.yml and fedora.yml (see below for templates)
8. `bundle exec rake umich:setup`
9. Start a rails server on the port appropriate for your vhost.  (Until we move to unix sockets)

*  _e.g. rails server --port 55501.  See the bottom of /etc/apache2/sites-enabled/quod_developers for the first three digits assigned to your uniquename.  Appending one of 01 through 05 to the three digits will yield a port which maps to your vhost on quod.lib.umich/demo01 - /demo05._



fedora.yml
```
development:
  url: http://localhost:8080/fedora/rest
  base_path: /uniquename-dev
```
solr.yml
```
# This is a sample config file that points to a solr core
development:
  url: http://localhost:8080/tomcat/quod-dev/solr-hydra/uniquename-dev
```

