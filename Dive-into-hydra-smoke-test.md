1. Use `rails new <project name> --skip-bundle` otherwise you'll be prompted for you sudo pw 
2. Change directory into your project dir.
3. **Add config/ to your .gitignore**
3. Make the additions to the Gemfile (see below for copy/pastable)
4. *Run* `bundle config local.active-fedora /quod-dev/dev/grosscol/active-fedora`
4. Run `bundle install --path=.bundle`
5. Run `rails generate hydra:install` 
6. Configure solr.yml, fedora.yml, and umich.yml.
7. Run `bundle package --all` for warbler's sake.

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
gem 'active-fedora', github: 'projecthydra/active_fedora', branch: 'issue739'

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
# This is a sample config file that points to a solr server for each environment
development:
  url: http://localhost:8080/tomcat/quod-dev/solr-hydra/uniquename-dev
```
umich.yml
```
development:
 tomcat_pwd:  HereComesThe401_You_Need_To_Change_This!
```
