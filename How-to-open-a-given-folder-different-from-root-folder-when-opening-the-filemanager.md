Simply, by **passing it as parameter into the url** :

http://mydomain.tld/filemanager/index.html?expandedFolder=my/sub/folder/

The given path should take the value from fileRoot folder value.

To be clear, if _fileRoot_ = "/home/user/files/", that means the desired folder, in the example above, is located into _/home/user/files/my/sub/folder/_.

See also : [[Passing parameters to the FM]]


### Combined use with _exclusiveFolder_ option
The use of `expandedFolder` parameter can be combined with `exclusiveFolder` option. 
[Read about exclusiveFolder option](https://github.com/servocoder/RichFilemanager/wiki/How-to-open-%28exclusively%29-a-given-subfolder)