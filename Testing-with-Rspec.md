Here are some things to remember when practicing TDD using Rspec:

* Make sure that the Rspec gem and its dependencies are installed by running `bundle install` (if you haven't done so already).
* Run `rspec --init` to automatically generate a `spec_helper` file. This has to be done only once per project.
* Add `require 'spec_helper'` at the top of your specs.
* `bundle exec rspec` to run all of your specs.