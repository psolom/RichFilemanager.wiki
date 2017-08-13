For a better integration into your UI, you can create your own theme.

## Create your new theme

Just copy-paste the default theme located in _"themes"_ folder. Rename it and tweak your css files.

* Notice that the _"filemanager.css"_ file is mandatory.
* The _"ie.css"_ file is optional. It relies on IE conditional comments. As you can see, the file itself does not contain only css but also conditional comments. If present the FM will automatically load the content and add it to the end of the HEAD section.


## Set-up the application

To make changes applied, don't forget to stipulate the name of the new theme into the `options`.`theme`
configuration option of your _"filemanager.config.json"_ file.

Here is an example of `flat-dark` theme : 

![Dark theme](http://image.prntscr.com/image/36ed7f7531454f75b5462764f02b2cbd.png)


## Want to share your theme or propose a new theme into the trunk version ?

Please send me an email servocoder [__at__] gmail.com or add the reference below.

* your theme ...