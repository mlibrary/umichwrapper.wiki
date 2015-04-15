1. Use `rails new <project name> --skip-bundle` otherwise you'll be prompted for you sudo pw 
2. Change directory into your project dir.
3. **Add config/ to your .gitignore**
3. Make the additions to the Gemfile (see below for copy/pastable)
4. Run `bundle install --path=.bundle`
5. Run `rails generate hydra:install` 
6. Configure solr.yml, fedora.yml, and umich.yml.
7. Run `bundle package --all` for warbler's sake.