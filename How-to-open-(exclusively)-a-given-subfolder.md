## Usage

Simply pass the `exclusiveFolder` GET parameter into the url.

http://mydomain.tld/filemanager/index.html?exclusiveFolder=/my/sub/folder/

The given value should take path relative to the user files storage folder.

To be clear, if user folder _"/home/user/files/"_, the application will **ONLY** open the folder _"/home/user/files/my/sub/folder/"_.

See also: [[Passing parameters to the FM]]


## Permissions on folder

**_IMPORTANT_**: `exclusiveFolder` parameter restricts the view, but it can be changed easily by user just by changing parameter value in URL.
In other words this method is not safe to prevent users for browsing the default root folder. This is not a permission mechanism. It just applies on displaying files.

Please, do use the connector technique on [how to setup dynamic user folder](https://github.com/servocoder/RichFilemanager/wiki/Specify-user-folder%2C-configuration-cases) to prevent users to access unwanted/forbidden folders.


## Combined use with _expandedFolder_ option

The use of `exclusiveFolder` parameter can be combined with `expandedFolder` option. 
[Read about expandedFolder option](https://github.com/servocoder/RichFilemanager/wiki/How-to-open-a-given-folder-different-from-root-folder-when-opening-the-filemanager)
