_All parameters contained in JS config file are detailed on [[Filemanager configuration file]] wiki page._

## Default case

Just copy the content of _"/scripts/filemanager.config.default.json"_ into _"/scripts/filemanager.config.json"_ and load the filemanager into your web browser, it should work.

The server root directory is automatically detected by the application and the default files repository is located into "userfiles/".

By default, `fileRoot` is set to _false_. In that case `serverRoot` value is not interpreted by the filemanager and considered as always _true_.

```javascript
        "serverRoot": true,
        "fileRoot": false,
```

## Specify another folder located under server root folder

If `serverRoot` is set to _true_, the application will search fileRoot folder under server root folder. You can specify manually `fileRoot` folder

```javascript
        "serverRoot": true,
        "fileRoot": "myapp/media/",
```
Don't forget the ending slash to `fileRoot` value. Note that there is not starting slash since it is added automatically.

## Specify a folder NOT located under server root folder

Set `serverRoot` to _false_ and set `fileRoot` to the desired folder, for example _"/home/johndoe/myfiles/"_. __Be sure the server user has READ and WRITE permissions on that specific folder__.

```javascript
        "serverRoot": false,
        "fileRoot": "/home/johndoe/myfiles/",
```

Don't forget the ending slash to `fileRoot` value.


## For setting dynamic fileRoot based on session 

see [[How to allow users to have their own folder ?]]
