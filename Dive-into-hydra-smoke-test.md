1. Run `rails new <project name> --skip-bundle` otherwise you'll be prompted for you sudo pw 
2. Change directory into your project directory.
3. **Add /config to your .gitignore**
3. Make the additions to the Gemfile (see below for copy/pastable)
4. `bundle config local.active-fedora /quod-dev/dev/grosscol/active_fedora`
5. `bundle install --path=.bundle`
6. `rails generate hydra:install` 
7. Configure solr.yml, fedora.yml, and umich.yml.
8. `bundle package --all` for warbler's sake.
9. `bundle exec rake umich:start`

Gemfile:
```gemfile
# Primary Hydra Dependency
gem 'hydra', '9.0.0'
# Pin slop to 3.x series for ruby 1.9.3 (jruby) compatibility
gem 'slop', '< 4.0'

# UMichwrapper
gem 'umichwrapper', github: 'mlibrary/umichwrapper', branch: 'master'
gem 'jruby-openssl'

# Active Fedora hack
gem 'active-fedora', github: 'projecthydra/active_fedora', branch: 'issue_734'

# rdf-tabular hack
gem 'rdf-tabular', '0.0.1'

# Preemptively require gems so that rails generate hydra:install will complete.
#   This is a vendorized gems issue with Bundle.with_clean_env
gem 'orm_adapter'
gem 'responders'
gem 'warden'
gem 'devise'
gem 'devise-guests', '~> 0.3'
gem 'bcrypt'
gem 'thread_safe'
```

fedora.yml
```
development:
  url: http://localhost:8080/tomcat/quod-dev/fedora/rest
  base_path: /uniquename/dev
```
solr.yml
```
# This is a sample config file that points to a solr core
development:
  url: http://localhost:8080/tomcat/quod-dev/solr-hydra/uniquename-dev
```
umich.yml
```
development:
 tomcat_pwd:  HereComesThe401_You_Need_To_Change_This!
```
