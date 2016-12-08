Since the RichFilemanager is able to manipulate files on your server, it is necessary to secure safely your application.

# Grant privileges to wanted users only

By default, everyone is able to access [user storage folder](https://github.com/servocoder/RichFilemanager/wiki/Specify-user-folder%2C-configuration-cases).
This is because you want you to be able to fix your **own rules** with your **own authentication mechanism**.

After deploying the Filemanager in a production environment you should declare the `auth()` function in [/connectors/php/filemanager.php](https://github.com/servocoder/RichFilemanager/blob/master/connectors/php/filemanager.php) file with your own implementation to be sure only wanted users can use it.

Here comes an example of _filemanager.php_ file where session variables are used for authentication:

```php
require_once('application/Fm.php');
require_once('application/FmHelper.php');

function auth() {
    session_start();
    return isset($_SESSION['authenticated']) && $_SESSION['user_type'] == 'admin';
}

$fm = Fm::app()->getInstance();
$fm->handleRequest();
```


# Configuration - security options

1) Refer to the [security](https://github.com/servocoder/RichFilemanager/wiki/Configuration-options#the-security-section) and [upload](https://github.com/servocoder/RichFilemanager/wiki/Configuration-options#the-upload-section) sections of the client-side configuration file.

2) Refer to the same sections in the configuration file of your connector, the location is specified in [[Configuration options]] article.

It's strongly recommended to use the default value of `upload`.`policy` configuration option ("**DISALLOW_ALL**") and specify the allowed files extension.


# Server scripts execution disabled

By default, all server scripts execution are disabled in the default `userfiles` folder.
See [.htaccess](https://github.com/servocoder/RichFilemanager/blob/master/userfiles/.htaccess) and [IIS](https://github.com/servocoder/RichFilemanager/blob/master/userfiles/web.config) files content.