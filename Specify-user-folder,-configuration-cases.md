_Path setup is specific for each connector. This article provides examples for **PHP connector**._

_All information about configuration files are detailed on [[Configuration options]] wiki page._


# Introduction

There are 2 options in the connector's [configuration file](https://github.com/servocoder/RichFilemanager/blob/master/connectors/php/config.php)
which affects the location of a storage folder of user files:

    serverRoot (bool)
    fileRoot (bool|string)

By combining values of these options you can change target location of storage folder.

_**serverRoot**_ - "true" by default, means that storage folder location is defined relative to the server root folder.
Set value to "false" in case the storage folder of user files is located outside server root folder.
If `fileRoot` options is set to "false", `serverRoot` value is ignored - always "true".

_**fileRoot**_ - "false" by default, means that storage folder is located under server root folder and named "userfiles".
You can set specific path to the storage folder of user files instead of "false" value with the following rules:
- absolute path in case `serverRoot` set to "false", e.g. "/var/www/html/filemanager/userfiles/"
- relative path in case `serverRoot` set to "true", e.g. "/filemanager/userfiles/"

You could change the options values in the configuration file, but it's not the only place to do this.

#### 1. Configuration file

Change values directly in the configuration file:

```php
$config = [
    ...
    "options" => [
        ...
        "serverRoot" => true,
        "fileRoot" => false,
        ...
    ],
    ...
];
```

#### 2. Upon configuring application

Change values upon configuring application in [/connectors/php/filemanager.php](https://github.com/servocoder/RichFilemanager/blob/master/connectors/php/filemanager.php):

```php
$config = [
    "options" => [
        "serverRoot" => true,
        "fileRoot" => false,
    ],
];

$fm = Fm::app()->getInstance($config);
$fm->handleRequest();
```

#### 3. Using "setFileRoot" method

Change values after configuring application with `setFileRoot` method in [/connectors/php/filemanager.php](https://github.com/servocoder/RichFilemanager/blob/master/connectors/php/filemanager.php):

```php
$fm = Fm::app()->getInstance();
$fm->setFileRoot("user_folder", true, true);
$fm->handleRequest();
```

Parameters of the `setFileRoot` method are as follows:

1. folder name or full path path (see examples below)
2. whether to create folder if it does not exist 
3. same as "serverRoot" configuration option



# Configuration examples


### Default case - user folder located inside the RichFilemanager root folder

The default user folder is named "**userfiles**" and located inside the RichFilemanager root folder.
After the application is deployed it should automatically detect the "userfiles" folder location, so you don't need to make any changes in configuration options, which looks as follows by default:

```php
    "serverRoot" => true,
    "fileRoot" => false,
```


### Specify user folder located UNDER server document root folder

* Setup configuration options

```php
    "serverRoot" => true,
    "fileRoot" => "/filemanager/files/", // relative path to a storage folder of user files
```

* Utilize `setFileRoot` method (alternative way)

```php
    $fm->setFileRoot("/filemanager/files/", true, true);
```


### Specify user folder located OUTSIDE server document root folder

* Setup configuration options

```php
    "serverRoot" => false,
    "fileRoot" => "/var/www/html/filemanager/files/", // absolute server path
```

* Utilize `setFileRoot` method (alternative way)

```php
    $fm->setFileRoot("/var/www/html/filemanager/files/", true, false);
```

**_IMPORTANT_**: If a storage folder of user files is located outside server document root folder, then the application is unable to define absolute URL to user files.
RichFilemanager still able to preview the files, but by reading them via connector URL instead of using absolute URL.

That means the preview URL will look similar to: 

    http://mydomain.com/my_project/filemanager/connectors/php/filemanager.php?mode=readfile&path=/image.jpg
    
Instead of absolute direct URL:
    
    http://mydomain.com/my_project/filemanager/files/image.jpg
    
This may cause problems in case integration RichFilemanager with WYSIWYG editors.

Luckily in most cases it's possible to specify URL to access storage folder explicitly.
See [[Handle preview URL]] article for the details.



# Setting dynamic user folder based on session
 
This example shows how to set storage folder path dynamically based on session variable.

Apply the code inside the [/connectors/php/filemanager.php](https://github.com/servocoder/RichFilemanager/blob/master/connectors/php/filemanager.php) file to restrict user storage folder. 

```php
session_start();
$fm = Fm::app()->getInstance();

// supposed that user folder name is passed in "userfolder" session variable
$folderPath = "/filemanager/files/" . $_SESSION["userfolder"];

$fm->setFileRoot($folderPath, true, true);
$fm->handleRequest();
```