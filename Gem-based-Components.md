This page describes how to create, distribute and use Adhearsion Components via Rubygems.

Rubygems is a packaging system for Ruby libraries.  You probably already know this, so I won't go into detail.  For more information visit [http://rubygems.org](http://rubygems.org).

But you're here because you want to share some cool functionality, or use functionality that other cool people have shared.  Starting with Adhearsion 1.0, the re-useable plugins known as "components" may be distributed as Gems.  

##1. Create##

Start by checking out the minimalist example component at [http://github.com/adhearsion/ahn_test_component](http://github.com/adhearsion/ahn_test_component).  Note the very basic structure: you have a `.gemspec` file that defines the package and your functionality that lives in `lib/my_component.rb`.  Note that the initial file should be named the same as your component, though that is not required.

Follow the standard component format, using `methods_for` to expose methods to Adhearsion's various namespaces.  There are 5 namespaces available:
```ruby
  :global   # Methods defined here are available everywhere in Adhearsion
  :dialplan # Methods exposed in dialplan.rb
  :events  # Methods exposed in events.rb
  :rpc       # Methods for use in Adhearsion's restful_rpc component
  :generators # FIXME where is this used?
```
##2. Share##

Create your project and upload it to Github.  Configure your project to publish to AhnHub by following the instructions at http://ahnhub.com/how

##3. Use##

Let's demonstrate this with an example: If you want to use the "ahn_test_component" gem, you would do the following:
```console
$ sudo gem install ahn_test_component
Successfully installed ahn_test_component-0.0.1
1 gem installed
Installing ri documentation for ahn_test_component-0.0.1...
Installing RDoc documentation for ahn_test_component-0.0.1...
$ cd my_ahn_app
```
From here you'll want to edit two files:
In config/startup.rb add a line similar to this:  

```
  config.add_component "ahn_test_component"
```  

Then create a file in config/components/ahn_test_component.yml that contains any configuration needed by the component.

TODO: Add a Rake task to copy a default component config into config/components.

That's it!