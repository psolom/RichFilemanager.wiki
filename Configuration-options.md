Since v2.0.0 RichFilemanager configuration options divided into two files: client-side and server-side.
The separation was done for the security reasons and also to provide an ability to setup client-side code as a standalone application, making it independent of the location of server-side connector scripts.
According to this approach you could move connector scripts outside web folder or even keep the client-side application and connector scripts on different servers.
To make it possible you have to setup the [api section](#the-api-section) of the client-side configuration file.



# Server-side configuration

SERVER-side configuration file is specific for each connector.
Moreover some connectors, like PHP, have multiple config files - for each storage.

For connectors which are designed as standalone packages and located at separate repositories you have to check repository 
ReadMe.md file or wiki section to get detailed information about configuration file(s) location and extensive description:

* [PHP connector repository](https://github.com/servocoder/RichFilemanager-PHP)
* [JAVA connector repository](https://github.com/fabriceci/RichFilemanager-JAVA/blob/master/src/main/resources/filemanager.config.default.properties)
* [Python 3 Flask connector repository](https://github.com/jsooter/RichFilemanager-Python3Flask)
* [NodeJS connector repository](https://github.com/dekyfin/RichFilemanager-NODE)
    
For connectors which are part of RichFilemanager package (built-in):

    None of built-in connectors provides standalone configuration file at the moment. 
    
Note that not all connectors provide configuration file.
If you haven't find a link to configuration file for your connector that means configuration options are hardcoded in the connector's code.
    


# Client-side configuration

RichFilemanager is a jQuery plugin, which means it accepts some options on plugin initialization step.
The rest and the most of configuration options are defined in a separate JSON file.

You can see 2 files in the [config folder](https://github.com/servocoder/RichFilemanager/tree/master/config).
Both should be copied and renamed as the following:

1. `filemanager.config.default.json` -> `filemanager.config.json`

Main configuration file. All scalar configuration options should be defined here.
[Reference](https://github.com/servocoder/RichFilemanager/wiki/Configuration-options#configuration-file).

2. `filemanager.init.js.example` -> `filemanager.init.js`

Plugin initialization file. Contains options for the plugin initialization step.
Callback functions are also here because JSON file format doesn't support a complex structures, like functions.
[Reference](https://github.com/servocoder/RichFilemanager/wiki/Configuration-options#plugin-parameters).



## PLUGIN INITIALIZATION FILE

Define RichFilemanager [plugin parameters](#plugin-parameters) here.
You can notice that `index.html` file contains the `$('.fm-container').richFilemanager()` line as well,
but it mostly serves just as fallback option (backward compatibility, e.g.).
As long as `config/filemanager.init.js` file exists the initialization in the `index.html` will be ignored.



## Plugin parameters

`baseUrl` - Default value _"."_. Base URL (relative or absolute) to access the RichFilemanager package folder. You may have to change default value if you use server-side framework which performs "publishing" of the package folder from secured location to some "dynamic" folder.

`callbacks`.`beforeCreateImageUrl` - Callback function. Provides an ability to modify URL of each image file previewed in the application.

`callbacks`.`beforeCreatePreviewUrl` - Callback function. Provides an ability to modify URL of each non-image file previewed in the application. It also will be called together with `beforeSelectItem` callback.

`callbacks`.`beforeSelectItem` - Callback function. Provides an ability to modify URL of file upon selecting it for WYSIWYG editor.

`callbacks`.`afterSelectItem` - Callback function. Provides an ability to perform actions after URL was passed to WYSIWYG editor.

`callbacks`.`beforeSetRequestParams` - Callback function. Provides an ability to modify request parameters before they have been sent to server. Expects object with request parameters to return.

`callbacks`.`beforeSendRequest` - Callback function. Provides an ability to prevent the sending of a request to the server. Expects boolean to return. Return _false_ to prevent a request. 

**Example:**

```javascript
$('.fm-container').richFilemanager({
    baseUrl: '.',
    callbacks: {
        beforeCreateImageUrl: function (resourceObject, url) {
            return url += 'modified=ImageUrl';
        },
        beforeCreatePreviewUrl: function (resourceObject, url) {
            return url += '&modified=previewUrl';
        },
        beforeSelectItem: function (resourceObject, url) {
            return url += '&modified=selectItem';
        },
        afterSelectItem: function (resourceObject, url) {
            // example on how to set url into target input and close bootstrap modal window
            // assumes that filemanager is opened via iframe, which is at the same domain as parent
            // https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy
            $('#target-input', parent.document).val(url);
            $('#modal', parent.document).find('.close').click();
        },
        beforeSetRequestParams: function (requestMethod, requestParams) {
            // add "jwt" parameter with "your_token" value to both GET and POST requests
            if (requestMethod === 'POST' && $.isArray(requestParams)) { // form parameters
                requestParams.push({name: "jwt", value: "your_token"});
            } else {
                requestParams.jwt = 'your_token';
            }
            return requestParams;
        },
        beforeSendRequest: function (requestMethod, requestParams) {
            // prevent all GET requests that lack "jwt" request parameter
            if (requestMethod === 'GET' && requestParams.jwt === undefined) {
                return false;
            }
            return true;
        }
    }
});
```



## CONFIGURATION FILE

Client-side configuration file is a JSON file which is organized in sections.
All options defined in the [default configuration file](https://github.com/servocoder/RichFilemanager/blob/master/config/filemanager.config.default.json) affect the client-side application solely and detailed below.



## The _options_ section

`theme` - Default value _"flat-dark"_. 2 themes are available in the package: `default` and `flat-dark`. You can create your own theme, simply by [following instructions](https://github.com/servocoder/RichFilemanager/wiki/Create-your-own-theme).

`showTitleAttr` - Default value _false_. Display title attributes on mouse hover (main panel only).

`showConfirmation` - Default value _true_. Do show a confirmation message after running actions.

`browseOnly` - Default value _false_. Allow users to browse only. Prevent upload/dowload and others interactions.

`fileSorting` - Default value _"NAME_ASC"_. Sorting files criteria. See [specific page](https://github.com/servocoder/RichFilemanager/wiki/How-to-change-files-and-folders-order-in-list) for available values.

`folderPosition` - Default value _"bottom"_. Position of folders in files/folders list. Takes value "bottom" or "top".

`quickSelect` - Default value _false_. Select file on main listing - avoid an extra click.

`logger` - Default value _false_. If set to _true_ the application will log some workflow actions to the browser debug console.

`allowFolderDownload` - Default value is _true_. Allow users to download a Zip archive of a specific folder and contents (including subfolders).

`allowChangeExtensions` - Default value is _false_. Allow users to change extension when renaming files.

`capabilities` - Take an array as value. By default, all capabilities handled by the application are available : _["select", "upload", "download", "rename", "copy", "move", "replace", "delete", "extract"]_. You can restrict it by suppressing some of them.



## The _language_ section

`default` - Default value _"en"_. Language code to display localized messages. Available languages are listed in [languages folder](https://github.com/servocoder/RichFilemanager/tree/master/languages).

`available` - Array of language codes to display in the language switcher. Listed values should correspond names of JSON translation files in the languages folder.



## The _formatter_ section

`datetime` - Datetime formatter object. Should contain parameters appropriate to [GlobalizeJs Date Module](https://github.com/globalizejs/globalize/blob/master/doc/api/date/date-formatter.md).



## The _filetree_ section

`enabled` - Default value _true_. Enable filetree (left-sided) panel.

`foldersOnly` - Default value _false_. Display files along with folders in the filetree panel. If set to _true_, only folders will be displayed.

`reloadOnClick` - Default value _true_. Reload folder content from server in the right panel when filetree item is clicked. If set to _false_, the click action just expanding/collapsing folder without reloading folder content from server.

`expandSpeed` - Default value _200_. Duration in milliseconds, determining how long the expand/collapse animation will run.

`showLine` - Default value _true_. Display line that adjoins to the filetree items.

`width` - Default value _200_. Default filetree panel width in pixels.

`minWidth` - Default value _200_. Minimum filetree panel width in pixels.



## The _manager_ section

`defaultViewMode` - Default value _"grid"_. Set default view mode: "grid" or "list"

`dblClickOpen` - Default value _false_. Takes double mouse click event to open files and folders. By default single click is used. 

`selection`.`enabled` - Default value _true_. Enable files selection with mouse click and dragging.

`selection`.`useCtrlKey` - Default value _true_. Enable selection with holding down Ctrl key and mouse clicking in addition to mouse dragging.

`renderer`.`position` - Default value _false_. The position of panel which display an index file content for the loaded folder (similar to how GitHub display the content of readme.md file). Possible positions: "bottom" and "top". The _false_ value means the panel is disabled.
 
`renderer`.`indexFile` - Default value _"readme.md"_. The name of file whose content is supposed to be rendered into renderer panel.



## The _api_ section

`lang` - Default value _"php"_. Set this to the server side language you wish to use. Available values: php, jsp, ashx, asp.

`connectorUrl` - Default value _false_. Url to server-side connector script. By default the application will determine it based on `lang` option. For PHP language it would be: _"{FM_base_url}/connectors/php/filemanager.php"_. Can be overwritten with an absolute url.

`requestParams` - Default value _{}_. Parameters which will be passed with each request to the connector. Parameters specified in "GET" object will affect only GET requests. The same is true for "POST". "MIXED" parameters will affect both request types: GET & POST.

```json
{
    "GET": {
        "name": "value"
    },
    "POST": {
        "name1": "value1",
        "name2": "value2"
    },
    "MIXED": {
        "name": "value"
    }
}
```



## The _security_ section

NOTE: The whole section is [implicit](#implicit-configuration-options). All options are come from the server-side and should not be defined explicitly.

`readOnly` - ([IMPLICIT](#implicit-configuration-options)) Allow write operations when set to _false_. Otherwise disable all modifications to the filesystem, including thumbnail generation.

`extensions`.`policy` - ([IMPLICIT](#implicit-configuration-options)) Takes value "ALLOW_LIST" / "DISALLOW_LIST". If is set to "ALLOW_LIST", only files with extensions that match `extensions`.`restrictions` list will be allowed, all other files are forbidden. If is set to "DISALLOW_LIST", all files are allowed except of files with extensions that match `extensions`.`restrictions` list.

`extensions`.`ignoreCase` - ([IMPLICIT](#implicit-configuration-options)) Whether extension comparison should be case sensitive.

`extensions`.`restrictions` - ([IMPLICIT](#implicit-configuration-options)) List of allowed / disallowed extensions, depending on the policy. The presence of an empty string ("") in list affects availability of files without extension.



## The _upload_ section

`multiple` - Default value _true_. Do enable multiple uploads, rely on [jQuery-File-Upload](https://github.com/blueimp/jQuery-File-Upload).

`maxNumberOfFiles` - Default value _5_. Maximum number of files to be processed per each multiple upload process. Only used when `multiple` is set to __true__. See [details](https://github.com/blueimp/jQuery-File-Upload/wiki/Options#maxnumberoffiles).

`chunkSize` - Default value _false_. To upload large files in smaller chunks, set this option to a preferred chunk size (in Bytes). If set to _false_, files will be uploaded as a whole. See [details](https://github.com/blueimp/jQuery-File-Upload/wiki/Options#maxchunksize).

`fileSizeLimit` - ([IMPLICIT](#implicit-configuration-options)) The maximum allowed file size (in Bytes). See [details](https://github.com/blueimp/jQuery-File-Upload/wiki/Options#maxfilesize).



## The _clipboard_ section

`enabled` - Default value _true_. Enable clipboard feature. Displayed at the header and inside context menu. Visibility is based on "copy" and "move" `capabilities`.

`encodeCopyUrl` - Default value _true_. Affect the "copy URL to clipboard" feature. Encode copied URL so it's safe to open in browser. Set to `false` if you want to copy URL as is.   



## The _filter_ section

Contains object which keys are filters names and values are file extensions that will be filtered out when the particular filter is applied.
You are free to modify extensions list for predefined filters. Also you can extend the filters list. Just add new a line with associated extensions.
If you added new filters make sure to update the [index.html](https://github.com/servocoder/RichFilemanager/blob/master/index.html#L69) file
and include appropriate HTML elements so that your filters become visible in the UI.



## The _search_ section 

`enabled` - Default value _true_. Enable search feature. Display search box (input element) in the UI.

`recursive` - Default value _false_. The search is performed relative to the currently open folder. By default it's just filtered the preloaded items (client-side approach). Set to `true` if you want to search files/folders recursively (server-side approach).

`caseSensitive` - Default value _false_. Define whether the search will be case sensitive or not.

`typingDelay` - Default value _500_. Enable search trigger on typing. Takes number value or _false_. Set to `false` in order to search by click the button.  



## The _viewer_ section

`absolutePath` - Default value _true_. Use absolute path to preview images and media files. If set to _false_ files will be previewed utilizing the connector path. Helpful when files aren't reachable by direct URL.

`previewUrl` - Default value _false_. Absolute URL that refers to storage folder of user files. Used along with `absolutePath` set to _true_. Can be specified explicitly in case the application unable to determine the URL itself.


##### _viewer.image_ - options for "image" viewer.

`image`.`enabled` - Default value _true_. Enable viewer to preview full size image.

`image`.`showThumbs` - Default value _true_. Show image previews in grid/list views.

`image`.`extensions` - Array of accepted images extensions (default are *jpg*, *jpe*, *jpeg*, *gif*, *png*, *svg*).


##### _viewer.video_ - options for "video" viewer.

`video`.`enabled` - Default value _true_. Enable viewer to preview media files via video player.

`video`.`extensions` - Array of accepted video files extensions (default are *ogv*, *mp4*, *webm*, *m4v*).

`video`.`playerWidth` - Default value _400_. Video player width in pixels.

`video`.`playerHeight` - Default value _222_. Video player height in pixels.


##### _viewer.audio_ - options for "audio" viewer.

`audio`.`enabled` - Default value _true_. Enable viewer to preview media files via audio player.

`audio`.`extensions` - Array of accepted audio files extensions (default are *ogg*, *mp3*, *wav*).


##### _viewer.iframe_ - options for "iframe" viewer

`iframe`.`enabled` - Default value _true_. Enable viewer to preview html and other appropriate files via iFrame.

`iframe`.`extensions` - Array of accepted files extensions (default are *htm*, *html*).

`iframe`.`readerWidth` - Default value _95%_. Viewer width in pixels.

`iframe`.`readerHeight` - Default value _600_. Viewer height in pixels.


##### _viewer.opendoc_ - options for "opendoc" viewer.

`opendoc`.`enabled` - Default value _true_. Enable viewer to preview pdf and OpenOffice files.

`opendoc`.`extensions` - Array of accepted files extensions (default are *pdf*, *odt*, *odp*, *ods*).

`opendoc`.`readerWidth` - Default value _640_. Viewer width in pixels.

`opendoc`.`readerHeight` - Default value _480_. Viewer height in pixels.


##### _viewer.google_ - options for "google" viewer.

`google`.`enabled` - Default value _true_. Enable viewer to preview files accepted by Google Docs Viewer.

`google`.`extensions` - Array of accepted files extensions (default are *doc*, *docx*, *xls*, *xlsx*, *ppt*, *pptx*).

`google`.`readerWidth` - Default value _640_. Viewer width in pixels.

`google`.`readerHeight` - Default value _480_. Viewer height in pixels.


##### _viewer.codeMirrorRenderer_ - options for CodeMirror renderer.

`codeMirrorRenderer`.`enabled` - Default value _true_. Enable renderer to display content of files accepted by [CodeMirror](https://codemirror.net/) text editor.

`codeMirrorRenderer`.`extensions` - Array of accepted files extensions (default are *txt*, *csv*).


##### _viewer.markdownRenderer_ - options for Markdown renderer.

`markdownRenderer`.`enabled` - Default value _true_. Enable renderer to display content of files accepted by [Markdown-it](https://github.com/markdown-it/markdown-it) parser.

`markdownRenderer`.`extensions` - Array of accepted files extensions (default are *md*).



## The _editor_ section

Options for CodeMirror editor. Specify extensions for files that you would like to be editable at the preview page.
Note that extensions should come from supported viewers (see above). At the moment editor is compatible with the following viewers:

- [iframe](#vieweriframe---options-for-iframe-viewer)
- [codeMirrorRenderer](#viewercodemirrorrenderer---options-for-codemirror-renderer)
- [markdownRenderer](#viewermarkdownrenderer---options-for-markdown-renderer)

`editable`.`enabled` - Default value _true_. Enable to edit files accepted by [CodeMirror](https://codemirror.net/) text editor.

`editable`.`theme` - Default value _"default"_. Set the editor theme. Available themes are listed [here](https://github.com/servocoder/RichFilemanager/tree/master/scripts/CodeMirror/theme/) (do not include css extension).

`editable`.`lineNumbers` - Default value _true_. Display line numbers into the editor

`editable`.`lineWrapping` - Default value _true_. Enable wrapping into the editor

`editable`.`codeHighlight` - Default value _true_. Enable code highlighter. This feature may slow-down the application.

`editable`.`matchBrackets` - Default value _true_. Causes matching brackets to be highlighted whenever the cursor is next to them.

`editable`.`extensions` - Array of files extensions for online edition (default are *txt*, *csv*, *md*).



## The _customScrollbar_ section

You can enable the [jquery custom scrollbar plugin](https://github.com/malihu/malihu-custom-scrollbar-plugin) to enhance UI. Notice, that this will decrease FM loading speed.

`enabled` - Default value _false_. Enable it by passing the value _true_.

`theme` - Default value _"inset-2-dark"_. Specify the scrollbar theme you want to use. See [available options](http://manos.malihu.gr/repository/custom-scrollbar/demo/examples/scrollbar_themes_demo.html).

`button` - Default value _true_. Add buttons to scrollbars (takes value _true_ or _false_).



## The _extras_ section

`extra_js` - Default empty array. Array of javascript files to load. For example use this to load tiny_mce_popup.js

`extra_js_async` - Default value _true_. Specify if request is asynchronous or not (takes value _true_ or _false_).



# Implicit configuration options

It's an important section that you should learn.
Some options can't be defined in the JSON configuration file explicitly due to security or other reasons.
However client-side code expects this parameters, so they should be defined in the server-side connectors and returned
upon "initiate" API request (see [API wiki article](https://github.com/servocoder/RichFilemanager/wiki/API#get-initiate)).
These can be options which extends existing sections, like `upload`.`fileSizeLimit`, and the complete new sections, like `security`.

Such options are marked as **(IMPLICIT)** in the list above, but not defined in the default configuration file,
because they will be overwritten by API call and won't take effect. Their presence may only confuse.