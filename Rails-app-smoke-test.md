1. Create a new rails project `rails new --skip-bundle myproject`

2. Change directory into your new project `cd myproject`

3. **Add config/* to .gitignore **

4. Adding the UMichwrapper github repo to your rails project's Gemfile and using bundle install should make the umich tasks available to rake:
```
# UMichwrapper
gem 'umichwrapper', github: 'mlibrary/umichwrapper', branch: 'master'
``` 
5. Run bundle install `bundle install --path=.bundle`

6. Run bundle package `bundle package --all` to allow warbler to package all the requirements.

7. Verify umich tasks are available with `bundle exec rake --tasks`

8. Create config/umich.yml as detailed below.
Minmally, you will need to specify the tomcat_pwd under the development group.
```yaml
development:
  tomcat_pwd: HereComesThe401_You_Need_To_Change_This!
```
The tomcat password can be found in /etc/tomcat7/tomcat-users.xml

9. Test the test the status task with `bundle exec rake umich:status`

10. Use `bundle exec rake umich:start` instead of `jetty:start` or `bundle exec rake umich:deploy` to simply deploy the rails app.

11. Make note of context at which the application is deployed.  That is the context at which you can access the deployed app on your vhost ($uname.quod.lib.umich.edu)