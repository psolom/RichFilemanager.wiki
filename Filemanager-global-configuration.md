Default [[Filemanager configuration file]] describes all possible options, but some settings should be defined before config file is loaded.

For example, you may want to locate Filemanager folder in some "dynamic" folder. This is useful when "publish" Filemanager folder from some secured location. It is a common action for some server-side frameworks. For this case define `_FMConfig` global scope variable before you load plugin scripts.

```javascript
window._FMConfig = {
    pluginPath: "/path/to/filemanager/folder"
};
```

_Note_: all global options affect client-side only. Don't forget to setup your server-side connector script likewise.

## Options list

`pluginPath` Default value _false_. The application will determine base plugin path as web server root directory. Can be overwritten to locale Filemanager folder in a custom location.