If you have any problem using RichFilemanager you may want to see what's happening on the server-side.


## PHP connector

Open the [config.php](https://github.com/servocoder/RichFilemanager/blob/master/connectors/php/config.php) file and edit the "logger" section.

To enable logger set `logger`.`enabled` option to _true_, also you can specify full path to logfile with `logger`.`file` option. 

Notice that, by default, logs are disabled and logfile location is defined by `sys_get_temp_dir()` PHP function:
- Linux: _/tmp/filemanager.log_
- Windows 7: _C:\Users\\%username%\AppData\Local\Temp\filemanager.log_


## The JSON configuration file

You can note that [JSON configuration file](https://github.com/servocoder/RichFilemanager/blob/master/config/filemanager.config.default.json) provides `options`.`logger` option to enable logger as well.
However it affect client-side notifications solely, which are logged to the **browser console**.