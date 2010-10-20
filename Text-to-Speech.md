##Overview##

There are several engines and approaches that may be used to generate [Text to Speech](http://en.wikipedia.org/wiki/Text_to_speech) (TTS) sound files for your voice-enabled applications. This includes the ability to generate sound files on a call by call basis on the fly through database driven applications. You may also create a group of custom sound files once that have the same 'brand' throughout your application without having to hire professional voice talent.

This page covers some of the numerous approaches to generating TTS files. We welcome additions to this page as developers explore more engines and uses of TTS in their applications.

##Howto##

TTS works by passing a text string to a TTS application and generating a sound file. That sound file is then played back to the caller as any other sound file woud be. If you are going to generate dynamic sound files on the fly from a database, you will need to use a [GUID](http://en.wikipedia.org/wiki/Guid) for unique filenames and a temporary directory to store them in. We recommend creating a subdirectory in the standard Asterisk sound files directory that uses your application name as follows:

    /var/lib/asterisk/sounds/you_ahn_app_name

This directory must be readable and writeable by the user that is running your Adhearsion application. Now, here is an example of how you may generate the temporary file names to be used to generate the TTS sound files:

    filename = COMPONENTS.your_ahn_app_name[:sound_dir] + new_guid

This generates a filename based on the directory you have set in your configuration file for you component as well as using the [new_guid](http://api.adhearsion.com/PseudoGuidGenerator.html#new_guid-instance_method) method of Adhearsion to generate the unique file name. The next step is to then invoke the engine you have chosen based on the unique method for each.

One thing to keep in mind when generating your files is the sample rate and format of your audio files that you will be using with Asterisk. Since Asterisk tends to be connected to the telephone network, an 8K sampling rate is generally what you will want to generate. Also, it is best to generate the format in the same format as the rest of your sound files, although not required since Asterisk may transcode audio formats. The best formats to generate are 'ulaw/alaw', 'gsm' or 'wav'.

##Cepstral##

[Cepstral](http://cepstral.com/) is a commercially licensed engine for TTS that is easy to install and use with good quality voices.

    text = "What I would like to say"
    system("swift -o #{filename}.wav -p audio/channels=1,audio/sampling-rate=8000 '#{text}'")
    play filename

The above shows generating the audio file from the filename generated generically above and then using the Cepstral Swift command.

##Festival##

[Festival](http://en.wikipedia.org/wiki/Festival_Speech_Synthesis_System) is an open source speech engine that may be freely downloaded and installed. While it is open source, frankly it is not the easiest to install or manage.

    text = "What I would like to say"
    system("echo #{text} | text2wave -o #{filename} -otype ulaw")
    play filename

##PlainTalk##

[PlainTalk](http://en.wikipedia.org/wiki/Plaintalk) is the speech engine included with OSX. If you are using a Mac for development, this is a great engine to use as you already have it and it may sound pretty good.

    text = "What I would like to say"
    system("say -v #{COMPONENTS.your_ahn_app_name[:sound_dir]} -o #{filename}.aiff #{text}")
    system("sox #{filename}.aiff -r 8000 -t ul #{filename}.ulaw")
    play filename

##VoiceForge##

[VoiceForge](http://voiceforge.com/) provides a web service based on SOAP/XML for passing a text string and returning an audio file. This is a great approach, given that you do not have to acquire a local TTS engine. VoiceForge also makes a multitude of different voice available that would be difficult to recreate on your own systems.

*Usage details coming soon...*