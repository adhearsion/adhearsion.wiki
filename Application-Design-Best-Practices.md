# Application Design Best Practices

This page is a repository of lessons-learned: what works well, and what does not. This comes from real-world experience building and running Adhearsion applications.

## Audio Prompts

Most telephony applications will eventually need more prompts than come with Asterisk.  Managing these is like managing images in a web application -- consideration needs to be made to keep things organized.

* Keep your audio prompts in an "assets" or "prompts" directory inside the application repository.  In this way your prompts will be versioned with your application.  Avoid the "public" directory so prompts are not accidentally served via Rails (unless, of course, you want this for some reason, eg. with Tropo).

* Where possible, tell Asterisk to play the audio prompts directly from your application.  This can be done by passing a full path to the audio prompt with methods like #play and #input.  Use your application root so this can be done programmatically: `play "#{AHN_ROOT}/prompts/my_menu"`

* Always store the highest quality audio format you can.  Someday, down the road, you will need to edit the prompt and in this way you can avoid generational loss.  If you need to generate a different format for use with Asterisk, do it as a Rake task and run it each time you deploy the code.  [Sox](http://sox.sourceforge.net/) will help with this task. See [this page on VoIP Info Wiki](http://www.voip-info.org/wiki/view/Convert+WAV+audio+files+for+use+in+Asterisk) for more details.

