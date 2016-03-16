1) Install AWS PHP SDK v.3

Amazon PHP SDK installation guide:
https://docs.aws.amazon.com/aws-sdk-php/v3/guide/getting-started/installation.html

If you don't have the Composer installed the simplest way to install SDK is to use ZIP archive.
You can find a link to download ZIP archive in the installation guide or follow it directly:
http://docs.aws.amazon.com/aws-sdk-php/v3/download/aws.zip

2) Unzip archive to /path/to/Filemanager/vendor folder

3) Setup your S3 settings in [/connectors/php/plugins/s3/filemanager.s3.config.php](https://github.com/servocoder/Filemanager/blob/master/connectors/php/plugins/s3/filemanager.s3.config.php)
 
4) Set "fileRoot" option to "/" in the Filemanager [configuration file](https://github.com/simogeo/Filemanager/wiki/Filemanager-configuration-file)

5) Check [how to utilize user-based folders](https://github.com/simogeo/Filemanager/wiki/How-to-allow-users-to-have-their-own-folder-%3F).