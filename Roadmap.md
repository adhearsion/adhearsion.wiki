##1.0 Goals##

###Improved documentation###

The documentation in places like the [Getting Started](http://adhearsion.com/getting_started) page of [http://adhearsion.com](http://adhearsion.com) and this Wiki will continue to need updates.  VOLUNTEERS WANTED!

###[Gem-based components](http://github.com/adhearsion/adhearsion/wiki/Gem-based-Components)###

This initiative is the result of talks at AdhearsionConf.  Adhearsion should be modified to support installing components as Gems.  If this task cannot be completed before 1.0, then it will go into the Post 1.0 tasks.

###Bundler support###

This is also tentative for 1.0.  If we do not support it natively, its use with Adhearsion should at least be documented.  If native support is not ready by 1.0, this will move to a Post 1.0 task.

###Critical Bugfixes###

The following bugs are identified as being in the critical path to releasing Adhearsion 1.0:
[https://adhearsion.lighthouseapp.com/projects/5871-adhearsion/milestones/83416-087](https://adhearsion.lighthouseapp.com/projects/5871-adhearsion/milestones/83416-087)

##Stable branch goals (Post 1.0)##

###Migrate Adhearsion tests back to RSpec###

Presently Adhearsion mostly uses a Ruby testing framework called Test-Spec, though it has a much smaller community and not nearly the number of features as a competing framework called RSpec. Adhearsion was on RSpec quite a while ago and certain portions of the Adhearsion codebase are tested with RSpec but, in this release, it'll be back on it entirely. It's a good rule of thumb for serious programming efforts to periodically refactor their unit tests and this will be good timing for the due maintenance.

###Application [testing](http://github.com/adhearsion/adhearsion/wiki/testing) framework###

Testing individual telephony applications is extremely difficult. The innovations being rolled into Adhearsion before this release will dramatically help the testability of telephony applications. After this release, all applications will be relatively testable to ensure QA programmatically. Some of this functionality will be built upon SIPr.

##Future Development ("Unstable" branch) goals:##

###Move to EventMachine###

EventMachine is a third-party library that essentially allows applications that make heavy use of sockets and events perform much better by utilizing the kernel timer and evented networking. This would have an added benefit of simplifying the Adhearsion codebase by allowing for the removal of most of Theatre.

EventMachine was not previously available on JRuby, but now it is.  Because of this, we can depend on EventMachine.

###[FreeSWITCH](http://github.com/adhearsion/adhearsion/wiki/FreeSWITCH) compatibility###

FreeSWITCH is another open-source telephony engine that's been catching on over the past couple years and offers some interesting benefits to application frameworks like Adhearsion, including some Asterisk presently cannot offer. Adhearsion's dialplan and other framework features will be available to use FreeSWITCH-powered Adhearsion applications.

###[YATE](http://github.com/adhearsion/adhearsion/wiki/YATE) compatibility###

Yate is an open-source telephony engine which promotes the philosophy that, with a good API exposed, it should be possible for virtually any kind of application to be built atop it. YATE doesn't have things such as voicemail, queues/agents, a feature-full conferencing abstraction or other common FS or Asterisk elements, leaving that to Adhearsion to implement. This is actually ideal, though it's not certain how possible or easy it will be to implement these atop YATE.