# Infrastructure-as-Code Cheat Sheet

A summary of places, patterns, commands and everything else we learned and used during #ZCamp2015

## Places

 * [HashiCorp's Atlas](https://atlas.hashicorp.com/boxes/search) - here you find loads of Vagrant baseboxes
 * [Chef Supermarket](https://supermarket.chef.io/) - here you find most of the available cookbooks that you can reuse
 * [Github (search for "cookbook")](https://github.com/search?utf8=%E2%9C%93&q=cookbook) - also worth a look if you don't find a specific cookbook on the supermarket -- not everyone uses supermarket yet
 * [Chef Resources Reference](https://docs.chef.io/resources.html) - this one lists all of the available built-in resources of Chef (e.g. `package`, `service`, `template`, etc..)
 * [Boxcutter Baseboxes](https://github.com/boxcutter) - here you find a set of well maintained Vagrant baseboxes for different operating systems

## Tools

 * [Chef](https://www.chef.io/) - a configuration management tool for provisioning nodes with software. It provides a DSL that abstracts from the underlying platform. It is also idempotent, which means you can run Chef several times and it will do only the work necessary to "converge" the system into it's desired state (think of incremental updates). 
 * [Vagrant](https://www.vagrantup.com/) - a tool for generically describing VM infrastructures via `Vagrantfile`. Thanks to it's plugin architecture there are multitude of provider (e.g. virtualbox, vmware, ec2, azure, ...) and provisioner (Chef, Puppet, Shell, ...) implementations available.
 * [Berkshelf](http://berkshelf.com/) - a dependency management tool for Chef cookbooks. It will take care of the cookbook dependencies stated in the `Berksfile`
 * [Packer](https://packer.io) - packer is a tool for automating the creation of Vagrant baseboxes. 
 * [Terraform](https://www.terraform.io/) - terraform allows for describing and managing cloud based infrastructures consisting of many dependent cloud resources (e.g. AWS eip + lb + keypair + instance) 
 * [Docker](https://docker.io) - docker is a containerization platform based on LXC containers and AUFS union filesystem
 * [Rake](https://github.com/ruby/rake) - a `make` like task runner for Ruby. It can run the tasks defined in a `Rakefile`
 * [Bundler](http://bundler.io/) - a tool for managing Ruby gem dependencies. It will resolve and download the gem packages defined in `Gemfile`

For cookbook testing:

 * [RuboCop](https://github.com/bbatsov/rubocop) - rubocop is a linter / style checker for Ruby. It can be tuned and configurd via `.rubocop.yml`
 * [Foodcritic](https://acrmp.github.io/foodcritic/) - foodcritic is linter / style checker for Chef cookbooks. It checks for [a set of rules](https://acrmp.github.io/foodcritic/#rules) which help you write better cookbooks. 
 * [ChefSpec](https://github.com/sethvargo/chefspec) - chefspec is a unit testing tool for Chef cookbooks. It records which Chef resources would be created during a Chef run, and you can assert on these.
 * [Serverspec](http://serverspec.org/) - serverspec provides resources and matchers for integration testing servers. For example you can assert that certain services are running, specific packages are installed, or that some files exist on a given server
 * [KitchenCI (test-kitchen)](http://kitchen.ci/) - test-kitchen is an integration testing framework for Chef cookbooks. It spins up VMs (even multiple, and in parallel) for testing against a real, converged system, e.g. using Serverspec
 * [CircelCI](https://circleci.com) - CircleCI is a hosted build system similar to TravisCI, but it's the only one that allows creation of docker containers during a build. Thus it's perfect for integration testing cookbooks via test-kitchen

## Rules of Thumb
  
 * Create a single "top-level" wrapper cookbook per node
 * For the "top-level" wrapper cookbook, lock the depenedencies and add the `Berksfile.lock` under version control
 * Attributes are per node, use them for configuration of a single node
 * Databags are global, use them if you want to share the same data across many nodes
 * Vagrant works well for static infrastructures and VMs only, but is not a good fit for elastic infrastructures (autoscaling) 


## Common Pitfalls (also: Neat Tricks and Tips)

### Chef shared folders are lost after `vagrant reload`

When developing / testing Chef recipes using Vagrant you might hit a point where Chef runs suddenly fail after a `vagrant reload` because the shared folder with the chef recipes which are usually mounted into the VM are suddenly lost. This is an [annoying known bug](https://github.com/mitchellh/vagrant/issues/5199) in Vagrant 1.7.2 (which should be fixed in 1.7.4 actually). You can make it work again by [deleting the `.vagrant/machines/<name>/virtualbox/synced_folder` cache file](https://github.com/mitchellh/vagrant/issues/5199#issuecomment-70603756).

### Computed attributes having stale values 

When you set an attributes in a recipe, you might notice that computed attributes based on the one you just changed still have the old value. This is indeed an annoying behaviour. Whenever you set an attribute in a recipe, and this attribute is being used to compute another attribute, you have to [re-evaluate the attributes by reloading the attributes file](http://lists.opscode.com/sympa/arc/chef/2013-08/msg00212.html).

### Reusing common parts in Chef environments

Sometimes you want to reuse common parts in Chef environments, e.g. "prod and test are mostly the same except for XYZ". There is no native include mechanism in Chef environments, but [hey it's just Ruby so you can easily do that ;-)](https://gist.github.com/ranjib/2f7e1482a3ac8f6e5bfc)

### Chef will only do what you say

Chef will only do what you say, e.g. removing `package "foo"` from your recipe will not remove the package from the system. If you want that you have to say it:
```ruby
package "foo" do
  action :remove
end
```


## Glossary

| Term | Definition |
| --- | --- |
| **cookbook** | the unit of reuse in Chef. It may contain attributes, recipes, files, templates, libraries, etc..
| **library cookbook** | a cookbook which contains libraries only that can be reused from within other cookbooks / recipes

 **"wrapper cookbook"**: a cookbook with the purpose of wrapping another cookbook, e.g. setting attribute values of the wrapped cookbook or augmenting it with additional functionality
 **"basebox"**:  a basebox in Vagrant denotes the binary image to start from, usually this is a vanilla operating system plus the vagrant user with passwordless sudo permissions
 **"immutable infrastructure"+*: the idea of keeping your infrastructure immutable, e.g. swapping out complete servers instead of updating servers
 **"infrastructure-as-code"**: the practice of treating your infrastructure like source code, e.g. represented as source code that is version controlled and tested etc..

## Commandline Cheat Sheet

### Vagrant

 * `vagrant init` - create an empty `Vagrantfile`
 * `vagrant up` - bring up a VM
 * `vagrant ssh` - connect via SSH to the VM
 * `vagrant status` - check the status of the VM
 * `vagrant reload` - restart the VM (e.g. after VM configuration changes)
 * `vagrant provision` - run the defined provisioners in the VM

*Note:* when using multi-vm `Vagrantfile`s you can pass the name of the VM as the second parameter (e.g. `vagrant up <name>`). If you don't pass the name the command will be executed for *all* VMs in the `Vagrantfile`. 
 
### Bundler

 * `bundle install` - resolve and install the development / build dependencies as defined in `Gemfile`. Upon success it will create `Gemfile.lock` which locks all dependencies (including transitive ones) to their resolved versions
 * `bundle exec <command>` - runs the given command using the gem versions defined by the `Gemfile.lock`

### Rake
 
 * `rake -T` - list the available tasks
 * `rake <taskname>` - run a specific task

### Test Kitchen

 * `kitchen init` - create an initial `.kitchen.yml` config
 * `kitchen list` - show instances(= platform + suite) and their status (running, converged, verified, etc)
 * `kitchen destroy` - destroy instances
 * `kitchen converge` - converge instances, i.e. apply the chef recipes
 * `kitchen verify` - run tests against a converged instance, e.g. using serverspec
 * `kitchen test` - shortcut for destroy + converge + verify
 * `kitchen login` - login to an instance via SSH

*Note:* when you have multiple platforms / suites to test against defined in your `.kitchen.yml` you can pass the name of the instance as the second parameter (e.g. `kitchen verify <instance>`). If you don't pass the name the command will be executed for *all* instances in the `.kitchen.yml` config. 
 
### Berkshelf

 * `berks install` - download cookbook dependencies as specified in `Berksfile`
 
### Foodcritic

 * `foodcritic` - run the Chef-level linting / codestyle checks

### Rubocop

 * `rubocop` - runs the Ruby-level linting / codestyle checks
 * `rubocop --auto-gen-config` - generates a `.rubocop.yml` config acting as a ToDo list
 * `rubocop --auto-correct` - tries to auto-correct common issues (e.g. whitespace, quoting, etc)
  
