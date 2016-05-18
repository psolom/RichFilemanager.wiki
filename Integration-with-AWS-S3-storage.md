1) Install AWS PHP SDK version >= 3.18.0

Amazon PHP SDK installation guide:
https://docs.aws.amazon.com/aws-sdk-php/v3/guide/getting-started/installation.html

If you don't have the Composer installed the simplest way to install SDK is to use ZIP archive.
You can find a link to download ZIP archive in the installation guide or follow it directly:
http://docs.aws.amazon.com/aws-sdk-php/v3/download/aws.zip

2) Unzip archive to [/connectors/php/plugins/s3/vendor](https://github.com/servocoder/RichFilemanager/blob/master/connectors/php/plugins/s3/vendor) folder

3) Setup your S3 settings in [/connectors/php/plugins/s3/config.php](https://github.com/servocoder/RichFilemanager/blob/master/connectors/php/plugins/s3/config.php)
 
4) Open your _"scripts/filemanager.config.json"_, and make sure the `fileRoot` is set to **'/'** and `allowFolderDownload` is set to **_false_**;

5) Create default "**userfiles**" folder in your S3 bucket OR set root folder with `setFileRoot($rootPath, true)`. Check [how to utilize user-based folders](https://github.com/servocoder/RichFilemanager/wiki/How-to-allow-users-to-have-their-own-folder) for details.

6) Check 