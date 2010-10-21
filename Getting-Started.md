This tutorial is not an introduction to Asterisk or VoIP in general. You can find plenty of excellent resources on these subjects, such as the fine [Asterisk: The Future of Telephony](http://downloads.oreilly.com/books/9780596510480.pdf) and the [Voip-Info.org Wiki](http://www.voip-info.org/wiki/view/Asterisk). We do have a page on how to install and configure Asterisk [here](http://github.com/adhearsion/adhearsion/wiki/Asterisk-Installation).

##How Adhearsion Works##

Adhearsion rests above Asterisk and encapsulates your entire application. Asterisk is configured to establish a connection to the separate Adhearsion process when a call comes. This connection lasts as long as the call does and is used by Adhearsion to instruct Asterisk how it should handle the call using a plain-text protocol called [AGI](http://www.voip-info.org/wiki-Asterisk+AGI).

Adhearsion also connects to the Asterisk Manager Interface (AMI) for 3rd party call control and events. More details on the AMI may be found [here](http://github.com/adhearsion/adhearsion/wiki/Asterisk-Manager-Interface).

##Getting Started##

Please refer to our Sandbox Getting Started page [here](http://adhearsion.com/getting_started).