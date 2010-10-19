##What is the Call Routing DSL?##

The call routing DSL is a way of expressing how numbers should route to a desired endpoint. Too often dialplans implement call routing monolithically with a command that looks like the following:

    dial "SIP/14445556666@vonage"

This carries with it a few assumptions:

* SIP will be the transport mechanism
* The SIP peer expects the e164 phone number to begin with a 1
* The "vonage" peer is properly defined within sip.conf and is accessible via IP to the telephony engine
* Necessary failover logic, if any, will be implemented separately and manually (carrying its own similar assumptions)

Because Adhearsion aims to empower the distribution of voice applications, we feel it is essential to de-couple this routing logic into something like this:

    dial 1_444_555_6666

Note: Ruby allows underscores in its Numeric literals for clarity.

This will allow any executer of this dialplan to properly route the phone number, provided the necessary call routes have been defined.

##Defining Call Routes##

This page is still a stub. I'll flesh it out as I have time.

##Experimental Syntax##

This page is just a place for me to throw ideas out there. When I settle on something I'll remove this page.

	provider {
  	  name :voxbone
  	  from
	}

	route {
  	  pattern /^8\d{2,3}$/

 	}

TODO: paste tests from old system into here so I can replicate that exact functionality