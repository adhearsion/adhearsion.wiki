Adhearsion v0.8.x now comes with a full REST  API for integration. This means that from virtually any language, you may invoke Adhearsion methods over HTTP. This is a powerful way to expose telephony capabilities to any modern web platform such as PHP/Cake, Python/Django, Perl, Java, etc.

##Installation##

Every Adhearsion project created comes with a restful_rpc component disabled by default. To enable the REST API simply do the following from within your Adhearsion project directory:

    ahn enable component restful_rpc

##Ruby Client Library##

A Ruby Gem has been posted on GitHub that may be used to access the Adhearsion RESTful RPC API. You may find it [here](http://github.com/jsgoecke/restful_adhearsion/tree/master). 