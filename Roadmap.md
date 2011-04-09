##1.0 Release Family Goals##

###v1.1.0 - Mid April 2011 - Ideas stolen from Rails###

####YAML App config####
Instead of setting variables in startup.rb, config would be done via YAML - this leads us nicely to...

####Environments####
Production, development, testing etc environments each with separate config.

####New Generators####
Apps, components, God, Capistrano, etc

###v1.1.1 - March 2011?###

####Further commands####
Add in some missing AGI commands so that calling execute directly can be a rare occurrence. Especially...

####TTS Support####
Support for TTS via app_swift, Tropo, etc should be really simple

###v1.2.0###

####Console####
Live interaction with the Adhearsion process to manipulate calls, view data, etc.

##Future Development ("Unstable" branch) goals:##

###Move to EventMachine###

EventMachine is a third-party library that essentially allows applications that make heavy use of sockets and events perform much better by utilizing the kernel timer and evented networking. This would have an added benefit of simplifying the Adhearsion codebase by allowing for the removal of most of Theatre.

EventMachine was not previously available on JRuby, but now it is.  Because of this, we can depend on EventMachine.

###Application [testing](testing) framework###

Testing individual telephony applications is extremely difficult. The innovations being rolled into Adhearsion before this release will dramatically help the testability of telephony applications. After this release, all applications will be relatively testable to ensure QA programmatically. Some of this functionality will be built upon SIPr.

###[[FreeSWITCH]] compatibility###

FreeSWITCH is another open-source telephony engine that's been catching on over the past couple years and offers some interesting benefits to application frameworks like Adhearsion, including some Asterisk presently cannot offer. Adhearsion's dialplan and other framework features will be available to use FreeSWITCH-powered Adhearsion applications.

###[[YATE]] compatibility###

Yate is an open-source telephony engine which promotes the philosophy that, with a good API exposed, it should be possible for virtually any kind of application to be built atop it. YATE doesn't have things such as voicemail, queues/agents, a feature-full conferencing abstraction or other common FS or Asterisk elements, leaving that to Adhearsion to implement. This is actually ideal, though it's not certain how possible or easy it will be to implement these atop YATE.
