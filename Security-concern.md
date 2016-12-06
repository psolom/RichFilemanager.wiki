Since the Filemanager is able to manipulate files on your server, it is necessary to secure safely your application.

# Grant privileges to wanted users only.

By default, everyone is able to use the Filemanager. This is because you want you to be able to fix your **own rules** with your **own authentication mechanism**.

After deploying the Filemanager in a production environment you should declare the `auth()` function in [/connectors/php/filemanager.php](https://github.com/servocoder/RichFilemanager/blob/master/connectors/php/filemanager.php) file with your own implementation to be sure only wanted users can use it.

Here comes an example of _filemanager.php_ file where session variables are used for authentication:

```php
require_once('BaseHelper.php');

function auth() {
    session_start();
    return isset($_SESSION['authenticated']) && $_SESSION['user_type'] == 'admin';
}

$fm = BaseHelper::getInstance();
$fm->handleRequest();
```

# Configuration - security options

1) Refer to the [security section on the configuration page](https://github.com/servocoder/RichFilemanager/wiki/Configuration-options#the-security-section).

2) Check "security" and "upload" configuration sections in the configuration file of your connector. The location of the configuration file is specified in [[Configuration options]] article.

# Server scripts execution disabled

By default, all server scripts execution are disabled in the default `userfiles` folder. See [.htaccess](https://github.com/servocoder/RichFilemanager/blob/master/userfiles/.htaccess) and [IIS](https://github.com/servocoder/RichFilemanager/blob/master/userfiles/web.config) files content.