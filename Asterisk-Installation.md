##Installing##

[Asterisk](http://asterisk.org/) may be installed in one of several ways depending on your needs:

* [Download](http://www.asterisk.org/downloads) and [compile](http://www.voip-info.org/wiki/index.php?page=Asterisk+Compile) from source
* Install with your local operating system [package manager](http://www.voip-info.org/tiki-index.php?page=Asterisk%20RPM)
  * Yum on RedHat/CentOS/Fedora
  * Apt-get on Debian/Ubuntu
  * Port on OSX
* Download and install one of the many available soft appliances
  * [AsteriskNOW](http://asterisknow.org/) (screencast available [here](http://blip.tv/file/1632679))
  * [TrixBox](http://www.trixbox.org/) (see the end of this page for specifics on TrixBox)
  * [Druid](http://voiceroute.net/druiducs)

We have also made available a screencast on howto install Asterisk available [here](http://blip.tv/file/1287554). There are further installation tips available from the [Voip-Info.org Asterisk Wiki](http://voip-info.org/wiki/view/Asterisk) available [here](http://www.voip-info.org/wiki-Asterisk%20installation%20tips).

##Configuring for Adhearsion##

After you have [installed](http://blip.tv/file/1287571) Adhearsion you now need to wire the two together.

####AGI - extensions.conf####

The configuration file, [extensions.conf](http://www.voip-info.org/tiki-index.php?page=Asterisk%20config%20extensions.conf), is located in /etc/asterisk and is used to create the [internal dialplan](http://www.voip-info.org/wiki/index.php?page=Asterisk+Dialplan+Introduction) for Asterisk. There are many approaches and philosophies to how you may use the internal Asterisk dialplan. The approach of Adhearsion is to separate the voice switching domain from the application logic domain, therefore minimizing the amount of dialplan logic written within Asterisk while maximizing control within Adhearsion. In general the extensions.conf dialplan is handling inbound calls in Asterisk, or calls that have been placed and then handed over to the dialplan as if they were inbound calls.

Therefore the perfect Asterisk dialplan would be to simply make an [AGI](http://www.voip-info.org/wiki-Asterisk+AGI) call to Adhearsion and would look like this:

    [my_context]
    exten => _.,1,AGI(agi://adhearsion_host)
    exten => _.,n,Hangup

The anatomy of the above dialplan code may be broken down as follows:

    [my_context]

This [context](http://www.voip-info.org/wiki-Asterisk+Dialplan+Introduction) is where a call is sent within the dialplan by Asterisk when it comes in over a [channel](http://www.voip-info.org/wiki/view/Asterisk+channels) or via an internal dial.

    exten =>
    exten =>

As show above, the 'exten' label is simply a keyword that defines an [extension](http://www.voip-info.org/tiki-index.php?page=Asterisk%20config%20extensions.conf#DefiningExtensions) in the Asterisk dialplan.

                  _.
                  _.

Here, the '_.' is used to [pattern match](http://www.voip-info.org/tiki-index.php?page=Asterisk+Extension+Matching) what is being dialed, may be alphanumeric, and determines when a particular application is invoked. In this particular case, we are stating that this should apply to all extensions in the context.

                        1
                        n

As shown above, this represents the [priority](http://www.voip-info.org/wiki/view/Asterisk+priorities) of the dialplan actions. Think of this as order in which the operations will be called.

                              AGI(agi://adhearsion_host)
                              Hangup

Finally, this represents the [application](http://www.voip-info.org/wiki-Asterisk+-+documentation+of+application+commands) being invoked at that step of the dialplan.

####AMI - manager.conf####

Please refer to this [page](http://docs.adhearsion.com/display/adhearsion/Asterisk+Manager+Interface).

##TrixBox Installation Instructions##

Here are the steps I followed in PBXConfig of trixbox to call adhearsion.

1. Create a custom destination named 'adhearsion'

        Custom Destination: custom-adhearsion,999,1
        Description: Adhearsion
        Notes: Transfer calls to ruby adhearsion

2. Open /etc/asterisk/extension_custom.conf and create the following context:

        [custom-adhearsion]
        exten => 999,1,NoOp( Call sent to adhearsion )
        exten => 999,n,AGI(agi://localhost)
        exten => 999,n,Hangup
        exten => h,1,Hangup

3. Create an Inbound Route to the custom application 'adhearsion'

4. Create a context in dialplan.rb of Adhearsion to accept calls from the custom-adhearsion context (note that - has to be replaced by _ in the name of contexts)

        custom_adhearsion {'
          ...
        }

Internally for testing purposes you may create a Misc Application / feature code 999 to call the custom application 'adhearsion' instead of always testing using inbound route.

*Source: [Swapn Blog](http://swapan.wordpress.com/2009/01/26/howto-setup-adhearsion-link-in-trixbox-26/)*