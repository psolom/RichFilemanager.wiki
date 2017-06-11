## Usage

Simply pass the `exclusiveFolder` GET parameter into the url.

http://mydomain.tld/filemanager/index.html?exclusiveFolder=/my/sub/folder/

The given value should take path relative to the user files storage folder.

To be clear, if user folder _"/home/user/files/"_, the application will **ONLY** open the folder _"/home/user/files/my/sub/folder/"_.

See also: [[Passing parameters to the FM]]


## Permissions on folder

**_IMPORTANT_**: `exclusiveFolder` parameter restricts the view, but it can be changed easily by user just by changing parameter value in URL.
In other words this method is not safe to prevent users for browsing the default root folder. This is not a permission mechanism.
It just applies on displaying files.

If you interested more secure solution you have to use server-side restriction, that is completely connector-specific.
Check out solutions for some connectors:

- [PHP connector](https://github.com/servocoder/RichFilemanager-PHP#specify-user-storage-folder)
- [Java connector](https://github.com/servocoder/RichFilemanager/wiki/Java-Spring-MVC-connector#configuration) 


## Combined usage

The use of `exclusiveFolder` parameter can be combined with `expandedFolder` option.
Read about [expandedFolder parameter](https://github.com/servocoder/RichFilemanager/wiki/How-to-open-a-given-folder-different-from-root-folder-when-opening-the-filemanager)
