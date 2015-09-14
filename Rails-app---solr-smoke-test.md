#### Create new rails project
1. `mkdir <project_name>`
2. `cd <project_name>`
3. `bundle init`
4. `echo "gem 'rails'" >> Gemfile`
5. `bundle install --path=.bundle``
6. Add /config to .gitignore

#### Add Umichwrapper to handle solr
1. Add umichwrapper to Gemfile:

  ```
  # UMichwrapper
  gem 'umichwrapper', github: 'mlibrary/umichwrapper', branch: 'master'
  ``` 
2. Run bundle install `bundle install --path=.bundle`

3. Create and configure config/solr.yml (see template below) by replacing `uniquename` with your own.

solr.yml
```
development:
  url: http://localhost:8080/tomcat/quod-dev/solr-hydra/uniquename-dev
```


#### Run you app
Start a rails server on the port appropriate for your vhost. e.g. `rails s Puma --port 55501`

_See the bottom of /etc/apache2/sites-enabled/quod_developers for the first three digits assigned to your uniquename.  Appending one of 01 through 05 to the three digits will yield a port which maps to your vhost: uniquename.quod.lib.umich/demo01 - /demo05._

_The entry for someguy is `Use vhost_quod_developer_private someguy 324` which maps to ports 32401 to 32405._

#### Viewing your app

Can use ssh forwarding to forward the port from the development server to a local port on your machine.

Can configure your application to work from behind our apache reverse proxy.