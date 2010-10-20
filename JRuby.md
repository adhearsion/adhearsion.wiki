[JRuby](http://jruby.codehaus.org/) is an entire Ruby interpreter written in Java. Put mildly, it's one of the shining of examples of what makes Ruby such a fantastic language.

An Adhearsion application running with JRuby has all of the following benefits:

* Full integration with the Java standard library and all third-party libraries. Examples:
  * Using ActiveRecord or Hibernate with JDBC to connect to an obscure legacy database
  * Using [Smack](http://www.igniterealtime.org/projects/smack) for solid [XMPP](http://en.wikipedia.org/wiki/Xmpp) support
  * Potentially write dialplans in Java or even other Java languages such as Javascript, Python, etc.
* Use Java with much cleaner syntax than normal
* Native-threading
* [Foreign Function Interface](http://en.wikipedia.org/wiki/Foreign_function_interface) (FFI) support using [Java Native Interface](http://en.wikipedia.org/wiki/Java_Native_Interface) (JNI)
* Access to many Java-only technologies such as [JMX](http://java.sun.com/javase/technologies/core/mntr-mgmt/javamanagement/)

##Installing JRuby##

Installing JRuby is quite easy and involves.

* Ensure you have a recent JDK, version 1.4 or greater
* [Download](http://dist.codehaus.org/jruby) the latest JRuby release
* Unpack it
* Add the <jruby-dir>/bin directory to your path
* Have fun!

    jruby -v
    jruby 1.1.6 (ruby 1.8.6 patchlevel 114) (2008-12-17 rev 8388) [x86_64-java]

A nice [Getting Started](http://wiki.jruby.org/wiki/Getting_Started) tutorial with more information can be found on the JRuby project website. You may also find additional installation details on the JRuby Wiki [here](http://wiki.jruby.org/wiki/Getting_Started#Installing_JRuby).

##Starting Adhearsion with JRuby##

JRuby has its own, separate gem repository and requires gems be installed using its own gem executable. If you have the normal Ruby interpreter installed on your system and wish for the global gem command to point to that, you can symlink the JRuby gem command to `/usr/local/bin/jem` to distinguish them.

Adhearsion has a separate `jahn` executable with a shebang line of `#!/usr/bin/env jruby`. If your jruby is available in your path, you can simply execute jahn directly as you would the ahn command.

    jahn start /path/to/my/app

If you're using Adhearsion from a folder (not installed as a gem) or if the `jahn` command points to the gem installed with the normal Ruby interpreter, give the full path to `jahn` command:

    /opt/adhearsion/bin/jahn start /path/to/my/app

If JRuby is not in your PATH, then simply run `jahn` using the jruby executable.

    /opt/jruby/bin/jruby /opt/adhearsion/bin/jahn start /path/to/my/app

##Using Java within Adhearsion##

When Adhearsion is running with JRuby, you can simply `require` a .jar file. If you created a component, the code below would go in it somewhere:

    require 'smack.jar'
    import org.jivesoftware.smack.XMPPConnection

    connection = XMPPConnection.new("jabber.org")
    connection.login "user", "password"


Browse Space

- Pages
- News
- Labels
- Attachments
- Bookmarks
- Mail
- Advanced
- Activity
	
Explore Confluence

- Popular Labels
- Notation Guide
	
Your Account

Log In

or Sign Up  
	
Other Features

    * View a printable version of the current page.
    *
    *

	
Add Content


Powered by Atlassian Confluence 2.10, the Enterprise Wiki.
Bug/feature request - Contact administrators
