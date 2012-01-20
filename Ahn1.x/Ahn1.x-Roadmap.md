####YAML App config####
Instead of setting variables in startup.rb, config would be done via YAML - this leads us nicely to...

####Environments####
Production, development, testing etc environments each with separate config.

##Future Development ("Unstable" branch) goals:##

###Move to EventMachine###

EventMachine is a third-party library that essentially allows applications that make heavy use of sockets and events perform much better by utilizing the kernel timer and evented networking. This would have an added benefit of simplifying the Adhearsion codebase by allowing for the removal of most of Theatre.

EventMachine was not previously available on JRuby, but now it is.  Because of this, we can depend on EventMachine.

###Application [testing](testing) framework###

Testing individual telephony applications is extremely difficult. The innovations being rolled into Adhearsion before this release will dramatically help the testability of telephony applications. After this release, all applications will be relatively testable to ensure QA programmatically. Some of this functionality will be built upon SIPr.

###[[FreeSWITCH]] compatibility###

FreeSWITCH is another open-source telephony engine that's been catching on over the past couple years and offers some interesting benefits to application frameworks like Adhearsion, including some Asterisk presently cannot offer. Adhearsion's dialplan and other framework features will be available to use FreeSWITCH-powered Adhearsion applications.
