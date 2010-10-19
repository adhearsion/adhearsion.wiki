Creating an elegant abstraction of the Asterisk Manager Interface is a very challenging task, indeed. Within Asterisk, the API for a module to send responses or events is almost as simplistic as can be: each module writes a raw string over the socket. Though the modules are expected to conform to the protocol's vague specification, not all do. The result is a truly horrendously un-designed, non-deterministic protocol which is extremely difficult to lex and parse consistently.

##High-level protocol details##

The Asterisk Manager Interface is a plain-text protocol in which key/value pairs are sent and received in stanzas. Each pair is separated by a colon, each line is separated by `\r\n` and each stanza is separated by `\r\n\r\n`. The simplest example of a sent action would be this:

    Action: Status\r\n
    \r\n

Note: the special characters are included escaped to be perfectly explicit. A visual line break has been added after each `\n` for clarity's sake.

To this action Asterisk should respond with

    Response: Success\r\n
    Message: <some message here>\r\n
    Header1: Value1\r\n
    Header2: Value2\r\n\r\n

...where Header1/Header2/etc are just placeholders. Not all responses have a "Message" header.

When a new connection sends a "Login" action, it can optionally specify whether it wishes to receive internal Asterisk events on the socket. Example events include hangup events, channel creation events, application execution events, and, in some cases, even events for when a party stops or starts talking.

Events are sent on the socket in realtime as they occur within Asterisk. They follow the following format:

    Event: EventNameHere\r\n
    Header1: Value1\r\n
    \r\n

An event or action can have any number of unique headers.

If this were all there were to the AMI protocol, it'd indeed be very easy to parse. However, because there was never a protocol abstraction mechanism within Asterisk, many nuances emerged over time with which we're unfortunately stuck. An implementer of an AMI library must identify and properly parse all of these edge cases.

When sending an action, the AMI client can optionally send a unique "ActionID" header along which, in theory, should be sent back with the response.

##"Immediate" responses##

Because there exists no protocol-enforcing abstraction within Asterisk, some lazy developers succeeded committing code which broke the AMI protocol's definition entirely. For example, the Queues application has the following response in some cases:

    >>Action: Queues\r\n
    >>ActionID: 1226459191.11838\r\n
    >>\r\n
    <<No queues.

Note: >> denotes data we send and << denotes data we receive

Additional documentation coming soon.

##Causal events##

Additional documentation coming soon.