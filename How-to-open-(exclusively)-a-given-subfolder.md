Simply, by **passing it as parameter into the url** :

http://mydomain.tld/filemanager/index.html?exclusiveFolder=my/sub/folder/

The given path should take the value from fileRoot folder value.

To be clear, if _fileRoot_ = "/home/user/files/", the filemanager will **ONLY** open  the folder  _/home/user/files/my/sub/folder/_.

See also : [[Passing parameters to the FM]]

### Permissions on folder
**Notice that this method is not safe to prevent users for browsing the default root folder.** This is not a permission mechanism. It just applies on displaying files.

Please, do use the [connector technique](https://github.com/servocoder/RichFilemanager/wiki/How-to-allow-users-to-have-their-own-folder) to prevent users to access unwanted/forbidden folders.

### Combined use with _expandedFolder_ option
The use of `exclusiveFolder` parameter can be combined with `expandedFolder` option. 
[Read about expandedFolder option](https://github.com/servocoder/RichFilemanager/wiki/How-to-open-a-given-folder-different-from-root-folder-when-opening-the-filemanager)
