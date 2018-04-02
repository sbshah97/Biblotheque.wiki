# Starters Guide

## Rubymine IDE  
[Download here](https://www.jetbrains.com/ruby/download/#section=linux). It's preferable to have a edu.in email for getting JetBrains educational license.

* Ensure to change the database.yml in the config directory to your MySQL username and password.

## Installing without Docker

## Ruby Version Manager (RVM) :
The ruby environment has been setup on the system using RVM as it gives us greater flexibility to use different versions of Ruby and install/remove gems [1] without breaking already installed packages.

You can install RVM using:

```bash
curl -sSL https://rvm.io/mpapis.asc | gpg --import -
\curl -sSL https://get.rvm.io | bash -s stable
```

## Rails :
The application had begun with a rails build of Rails 4.0 on Ruby 2.0. The newer version of Rails 4.2 was not back-compatible with Rails 4.0 and was not ported for a long time. The application has now been ported to the latest Rails 5.0.0 (due to the back-compatibility added) running on Ruby 2.3.2.

You can install Ruby 2.3.2 using :

```bash
rvm install 2.3.2
rvm use 2.3.2 --default
```

Bundler package for installation through Gemfile

```bash
gem install bundler
gem install rails -v 4.0.0
```

To install mysql gem, you need the C headers for compiling the gem. This requires the `libmysqld-dev` library
```bash
sudo apt install libmysqld-dev
gem install mysql2
```

To install few JS gems, you need NodeJS installed on your system:
`sudo apt install nodejs`

Finally run `bundle install` in your Project root


### Installing with Docker
* The Docker Documentation has some amazing documentation on how to set up docker on your local system. Check out the [link](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/) here!

* Please refer to this [link](https://github.com/nooptr/docker-rails-mysql) for more information on how this image is set up.

* Run `docker-compose up` to boot up the application and get it running.

## Quick start:

* **current_user** - variable is available throughout any of the views / controllers (but not models) and returns the User object for the currently logged in user who is doing the action. The variable is obviously :P thread-safe and can be used directly as if being used as a global variable. **No update or save action should be performed on this object.**

* **load_and_authorize_resource** - this function should be called right after the Controller class declaration (look at other controllers for example). This ensures that the permissions for the user are checked before they can get inside any action in the controller.

* **can? :do_something, ModelName** - to check if an user has “do_something” permission on the “ModelName” model, you can put it in a condition for example:

Here the if condition can be put anywhere in the Model, View or Controller but the ModelName must be used to indicate the permission. You can use any model name