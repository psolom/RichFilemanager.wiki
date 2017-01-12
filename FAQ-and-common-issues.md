
## The filemanager does not work anymore after last update?

Please compare [filemanager.config.default.json](https://github.com/servocoder/RichFilemanager/blob/master/config/filemanager.config.default.json) to your JSON configuration file to be sure a new config options has not be added or renamed.


## I get an error uploading some files

This is probably a file size upload limit issue.

[fileSizeLimit](https://github.com/servocoder/RichFilemanager/blob/master/config/filemanager.config.default.json#L54) config option allow you to set the file size limit for transfer.

**_Important_**: server settings (`upload_max_filesize` and `post_max_size` in php.ini) take precedence over the `fileSizeLimit` option. So check your server settings.
