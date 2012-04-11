[JRuby](http://jruby.org/) is an entire Ruby interpreter written in Java.  An Adhearsion application running with JRuby has all of the following benefits:

* Full integration with the Java standard library and all third-party libraries. Examples:
  * Using ActiveRecord or Hibernate with JDBC to connect to an obscure legacy database
  * Using [Smack](http://www.igniterealtime.org/projects/smack) for solid [XMPP](http://en.wikipedia.org/wiki/Xmpp) support
  * Potentially write dialplans in Java or even other Java languages such as JavaScript, Python, etc.
* Use Java with much cleaner syntax than normal
* Robust, native threading, including the ability to run across multiple CPUs
* [Foreign Function Interface](http://en.wikipedia.org/wiki/Foreign_function_interface) (FFI) support using [Java Native Interface](http://en.wikipedia.org/wiki/Java_Native_Interface) (JNI)
* Access to many Java-only technologies such as [JMX](http://java.sun.com/javase/technologies/core/mntr-mgmt/javamanagement/)

## Installing JRuby

Installing JRuby is quite easy and involves the following:

* Ensure you have a recent JDK, version 1.4 or greater
* Install [RVM](http://rvm.beginrescueend.com)
* Install jruby (`rvm install jruby`)
* Have fun!

A nice [Getting Started](http://wiki.jruby.org/wiki/Getting_Started) tutorial with more information can be found on the JRuby project website. You may also find additional installation details on the JRuby Wiki [here](http://wiki.jruby.org/wiki/Getting_Started#Installing_JRuby).

## Using Java within Adhearsion

When Adhearsion is running with JRuby, you can simply `require` a .jar file. If you created a plugin, the code below would go in it somewhere:

    require 'smack.jar'
    import org.jivesoftware.smack.XMPPConnection

    connection = XMPPConnection.new "jabber.org"
    connection.login "user", "password"
