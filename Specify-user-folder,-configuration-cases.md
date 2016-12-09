_Path setup is specific for each connector. This article provides examples for **PHP connector**._

_All information about configuration files are detailed on [[Configuration options]] wiki page._


# Introduction

There are 2 options which affects user files storage folder in the connector's [configuration file](https://github.com/servocoder/RichFilemanager/blob/master/connectors/php/config.php):

    serverRoot (bool)
    fileRoot (bool|string)

By combining values of these options you can change target location of user folder.

_**serverRoot**_ - "true" by default, means that user folder location is defined relative to the server root folder.
Set value to "false" in case the user folder is located outside server root folder.
If `fileRoot` options is set to "false", `serverRoot` value is ignored - always "true".

_**fileRoot**_ - "false" by default, means that user folder is located under server root folder and named "userfiles".
You can set specific path to user storage folder instead of "false" value with the following rules:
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


#### Default case - "userfiles" folder located under server root folder

The default user folder is named "**userfiles**" and located inside the RichFilemanager root folder.
After the application is deployed it should automatically detect the "userfiles" folder location, so you don't need to make any changes in configuration options, which looks as follows by default:

```php
    "serverRoot" => true,
    "fileRoot" => false,
```


#### Specify user folder located UNDER server root folder

* Setup configuration options

```php
    "serverRoot" => true,
    "fileRoot" => "/filemanager/files/", // relative path to server root folder
```

* Utilize `setFileRoot` method

```php
    $fm->setFileRoot("/filemanager/files/", true, true);
```


#### Specify user folder located OUTSIDE server root folder

* Setup configuration options

```php
    "serverRoot" => false,
    "fileRoot" => "/var/www/html/filemanager/files/", // absolute server path
```

* Utilize `setFileRoot` method

```php
    $fm->setFileRoot("/var/www/html/filemanager/files/", true, false);
```

**_IMPORTANT_**: If you store files outside server root folder the application is unable to define preview URL of the files.
RichFilemanager still able to show preview of the files but by reading them via connector URL instead of using absolute URL.

That means your files URL looks similar to: 

    http://mydomain.com/my_project/filemanager/connectors/php/filemanager.php?mode=readfile&path=/image.jpg
    
Instead of absolute direct URL:
    
    http://mydomain.com/my_project/filemanager/files/image.jpg
    
This may cause problems in case integration RichFilemanager with WYSIWYG editors.



# Setting dynamic user folder based on session
 
This example shows how to set user folder path dynamically based on session variable.

Apply the code inside the [/connectors/php/filemanager.php](https://github.com/servocoder/RichFilemanager/blob/master/connectors/php/filemanager.php) file to restrict user file storage folder. 

```php
session_start();
$fm = Fm::app()->getInstance();

// supposed that user folder name is passed in "userfolder" session variable
$folderPath = "/filemanager/files/" . $_SESSION["userfolder"];

$fm->setFileRoot($folderPath, true, true);
$fm->handleRequest();
```