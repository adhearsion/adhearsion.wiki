A "dialplan" in the Adhearsion world of telecom terminology means "the call flow logic which controls phone calls". Virtually all Adhearsion applications have a file named `dialplan.rb` in the app's root directory and is invoked in response to an [AGI](http://www.voip-info.org/wiki-Asterisk+AGI) call from Asterisk. This page is an overview of the `dialplan.rb` and how to use it effectively in your application.

Before the dialplan can be executed, you must ensure Asterisk has been installed and configured properly. See the [Asterisk Installation](http://github.com/adhearsion/adhearsion/wiki/Asterisk-Installation) page for help.

##The Dialplan at a glance##

To jump right in, let's analyze the following Adhearsion dialplan:

    internal {
      play 'hello-world'
    }

    incoming {
      play 'goodbye'
    }

    outgoing {
      dial("IAX2/my.id@voipjet/19095551234", :name=>"John Doe", :caller_id=>"9095551234")
    }

##Notes on terminology##

There exists little unanimous support for anything in the telephony world and Adhearsion's use of some terms has been criticized by orthodox telephony engineers. The official position of the Adhearsion project is that telephony terminology in general sucks and Adhearsion has no reservations about repurposing words, even if it breaks a tradition that's been in place for half a century.

The term "dial plan" in traditional telephony circles usually means a set of (usually static) digit patterns which a particular phone considers to be valid. In traditional telephony jargon, Adhearsion's dialplan would be IVR code, but it's strongly recommended to never use the term IVR in the context of Adhearsion simply because it's a legacy jargon that Adhearsion tries to distance itself from for simplicity's sake.

Also note that the term "dialplan" shouldn't be spelled "dial plan" and shouldn't be capitalized. It's one word because Adhearsion assigns it a special meaning.

##Methods##

[Adhearsion::VoIP::Asterisk Module](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk.html)

* [check_voicemail](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk.html#check_voicemail-instance_method)
* [dial](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk.html#dial-instance_method)
* [duration_of](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk.html#duration_of-instance_method)
* [say_digits](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk.html#say_digits-instance_method)
* [voicemail_main](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk.html#voicemail_main-instance_method)

[Adhearsion::VoIP::Asterisk:Commands Module](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html)

* [answer](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#answer-instance_method)
* [disable_feature](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#disable_feature-instance_method)
* [dtmf](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#dtmf-instance_method)
* [enable_feature](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#enable_feature-instance_method)
* [execute](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#execute-instance_method)
* [get_variable](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#get_variable-instance_method)
* [hangup](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#hangup-instance_method)
* [input](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#input-instance_method)
* [join](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#join-instance_method)
* [jump_to](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#jump_to-instance_method)
* [last_dial_status](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#last_dial_status-instance_method)
* [last_dial_successful?](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#last_dial_successful%3F-instance_method)
* [last_dial_unsuccessful?](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#last_dial_unsuccessful%3F-instance_method)
* [menu](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#menu-instance_method)
* [messages_waiting?](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#messages_waiting%3F-instance_method)
* [next_message](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#next_message-instance_method)
* [play](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#play-instance_method)
* [queue](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#queue-instance_method)
* [raw_response](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#raw_response-instance_method)
* [read](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#read-instance_method)
* [record](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#record-instance_method)
* [set_variable](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#set_variable-instance_method)
* [speak](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#speak-instance_method)
* [variable](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#variable-instance_method)
* [voicemail](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#voicemail-instance_method)
* [with_next_message](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#with_next_message-instance_method)
* [write](http://api.adhearsion.com/Adhearsion/VoIP/Asterisk/Commands.html#write-instance_method)

##Specifying more than one dialplan file##

You may want to segment your lengthy dialplan into more than one file. To do this, you may edit the `.ahnrc` file that is in the root directory of your Adhearsion project. By default, the following configuration is in the `.ahnrc` file:

    dialplan: dialplan.rb

You may add additional dialplan files by simply passing the `dialplan:` option an array as follows:

    dialplan: ["dialplan.rb", "dialplan2.rb", "my_project/dialplan3.rb"] 

##Contexts##

Adhearsion contexts are ways of defining entry points for calls to begin in the dialplan.rb file.

###Asterisk contexts with underscores.###

When a call comes into Adhearsion from `extensions.conf`, Adhearsion will automatically execute its own context which carries the same name as from `extensions.conf`. This creates a small incompatibility in Asterisk's acceptance of dashes as a context name. Adhearsion works around this by automatically converting any dashes to underscores. For example, the `extensions.conf` context name "my-context" would execute the Adhearsion context "my_context".

###How Adhearsion parses dialplan.rb###

Adhearsion will only parse `dialplan.rb` when (1) Adhearsion initializes or (2) when `dialplan.rb` is modified. For this reason, the parsing of `dialplan.rb` occurs outside of the context of any call and the context bodies (the code between the curly braces) are simply stored off as objects. When a call comes in, Adhearsion uses a feature called `instance_eval` to run your contexts within an ExecutionEnvironment object specific to that particular call.

##Defining contexts programmatically##

Because the `dialplan.rb` is pure Ruby, you have the full language at your disposal when defining contexts. Usually you don't need this robustness but it does allow you to do things like this:

    1.upto 5 do |number|
      send "context_#{number}" do
        play "Hello world"
      end
    end

If that Ruby seems a bit too complicated, don't worry about it. You're probably better off defining contexts manually.

Additionally, because the contexts are interpreted outside of any ExecutionEnvironment object, you can't do something like this:

    name = get_variable "CONTEXT_SUFFIX"
    send "context_#{name}" do
      play "hello-world"
    end

Normal dialplan methods such as `get_variable` are not usable outside of any context.

##Accessing the Asterisk Manager Interface (AMI) from your dialplan##

If you have connected your Adhearsion instance to the [AMI](http://docs.adhearsion.com/display/adhearsion/Asterisk+Manager+Interface), then it is possible to use this interface from the dialplan. This could either be in your `dialplan.rb` or within a [component](http://docs.adhearsion.com/display/adhearsion/Components) in `methods_for :dialplan do`.

    options = { "Channel"  => 'SIP/12125551212@sipphone.com',
                "Context"  => 'my_context',
                "Exten"    => 's',    
                "Priority" => '1',              
                "Async"    => 'true' }   

    result = Adhearsion::VoIP::Asterisk.manager_interface.originate options

    #or you may do a call_int_context as well

    result = Adhearsion::VoIP::Asterisk.manager_interface.call_into_context 'SIP/3000', 'my_context'

