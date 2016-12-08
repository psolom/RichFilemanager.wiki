1) Install AWS PHP SDK version >= 3.18.0

Amazon PHP SDK installation guide:
https://docs.aws.amazon.com/aws-sdk-php/v3/guide/getting-started/installation.html

If you don't have the Composer installed the simplest way to install SDK is to use ZIP archive.
You can find a link to download ZIP archive in the installation guide or follow it directly:
http://docs.aws.amazon.com/aws-sdk-php/v3/download/aws.zip

2) Unzip archive to [/connectors/php/plugins/s3/vendor](https://github.com/servocoder/RichFilemanager/blob/master/connectors/php/plugins/s3/vendor) folder.

3) Setup S3 storage settings in [/connectors/php/plugins/s3/config.php](https://github.com/servocoder/RichFilemanager/blob/master/connectors/php/plugins/s3/config.php). Alternatively could also do it during application initialization (see the code snippet below).  
 
4) Create folder in your S3 bucket to store user files. S3 plugin defines "**userfiles**" as default user folder name, you can change it with `setFileRoot` method (see the code snippet below).

5) Enable S3 plugin and configure application in [/connectors/php/filemanager.php](https://github.com/servocoder/RichFilemanager/blob/master/connectors/php/filemanager.php):

```php
require_once('application/Fm.php');
require_once('application/FmHelper.php');

$config = [
    'plugin' => 's3', // enable S3 plugin
    's3' => [
        'settings' => [
            'region' => 'your region',
            'bucket' => 'your aws s3 bucket',
            'credentials' => [
                'key' => 'your aws s3 key',
                'secret' => 'your aws s3 secret',
            ],
            'defaultAcl' => 'public-read',
            'debug' => false,
        ],
    ],
];

$fm = Fm::app()->getInstance($config);

// setup user files storage folder
$fm->setFileRoot('your_s3_folder', false);

$fm->handleRequest();
```