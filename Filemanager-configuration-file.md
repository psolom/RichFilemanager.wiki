The Filemanager uses now a JSON file for sharing configuration between the client-side (javascript part) 
 and the server-side (connector part).

The Filemanager is highly customizable by changing vars values into config files. It is organized in sections.

The default configuration file is visible from code source repository : https://github.com/servocoder/Filemanager/blob/master/scripts/filemanager.config.default.json

*For more information on Filemanager setup, see also [[Specify user folder, configuration cases]]*

## The _options_ section

`culture` Default value _"en"_. Set culture to display localized messages. Available languages are listed in [languages folder](https://github.com/servocoder/Filemanager/tree/master/scripts/languages).

`lang` Default value _"php"_. Set this to the server side language you wish to use - options: php, jsp, lasso, asp, cfm, ashx, asp, pl.

`theme` Default value _"flat-dark"_. 3 themes are available in the package: `default`, `flat-dark`, `flat-turquoise` and `flat-oil`. You can create your own theme, simply by [following instructions](https://github.com/servocoder/Filemanager/wiki/Create-your-own-theme).

`defaultViewMode` Default value _"grid"_. Set default view mode : 'grid' or 'list'

`autoload` Default value _true_. Autoload text in GUI - If set to false, set values manually into the HTML file

`showFullPath` Default value _false_. Display full path or not.

`showTitleAttr` Default value _false_. Display title attributes on mouse hover (main panel only).

`browseOnly` Default value _false_. Allow users to browse only. Prevent upload/dowload and others interactions.

`showConfirmation` Default value _true_. Do show a confirmation message after running actions

`showThumbs` Default value _true_. Show image previews in grid/list views?

`generateThumbnails` Default value _true_. Generate thumbnails using PHP to increase performance on listing directory. Can take value _true_ or _false_. Thumbnails are stored into the invisible folder '_thumbs'. If you want to make it visible, just remove it from `unallowed_files` configuration section.

`cacheThumbnails`. Default value _true_. If set to `false`, it will generate thumbnail without caching them. Decreased performance.

`searchBox` Default value _true_. Display search box on the bottom (left) to let user filter results on special files. Can take value _true_ or _false_.

`listFiles` Default value _true_. Display files in left column (filetree). If set to _false_, will display only folders. Can take value _true_ or _false_.

`fileSorting`: Default value _default_. Can take value "default", "NAME_ASC", "NAME_DESC", "TYPE_ASC", "TYPE_DESC", "MODIFIED_ASC", "MODIFIED_DESC", see [specific page for options](https://github.com/servocoder/Filemanager/wiki/How-to-change-files-and-folders-order-in-list).

`quickSelect`: Default value _false_. Select file on main listing - avoid an extra click.

`chars_only_latin`: Default value _true_. To allow non-latin characters into folders name, just set it to _false_.

`splitterWidth`: Default left column width in pixel. Default to _200_ (should be set as numeric value).

`splitterMinWidth`: Default left column width in pixel. Default to _200_ (should be set as numeric value).

`dateFormat` Default value _"d M Y H:i"_. Format of the date to display, related to connector. For example see date function page for PHP : http://www.php.net/manual/en/function.date.php 

`serverRoot`. By default _true_. By default, the application will search *fileRoot* folder under server root folder. If `fileRoot` is set to _false_, `serverRoot` value is not interpreted by the filemanager -always _true_.

`fileRoot`. Default value _false_. The application will determine the path itself. Can be overwritten, to display a specific folder under server root or a folder not located under Server root directory. If used with `serverRoot` set to _true_, do not provide initial slash to `fileRoot` value.

`fileConnector`. Default value _/connectors/(options.lang)/filemanager.(options.lang)_. Path to server-side connector script. By default the application will determine it based on `lang` option. For PHP language it would be: _/connectors/php/filemanager.php_. Can be overwritten to your own connector script path. 

`baseUrl`. Default value _false_. The application will determine the path itself. Can be overwritten, to display a folder not located under Server root directory.

`capabilities`. Take an array as value. By default, all capabilities handled by the application are available : _["select", "download", "rename", "move", "delete"]_. You can restrict it by suppressing some of them. 

`logger`. Default value _false_. If set to _true_ the filemanager will log server-side action into _/tmp/filemanager.log_ file by default. If you want to change the default file path , **add the key `logfile`** to the JSON file with the desired value - for example : `"logfile": "C:/filemanager_log.txt"`

`plugins`. Plugins to init. Implementation not completed yet.

## The _security_ section

`allowFolderDownload`: Default value is _false_. Allow users to download a Zip archive of a specific folder and contents (including subfolders).

`allowChangeExtensions`: Default value is _false_. Allow users to change extension when renaming files.

`allowNoExtension`: Default value is _false_. If set to _true_, allow users to upload file with no extension.

`normalizeFilename`. Default value is _true_. Transliterate and sanitize file/folder name, replaces gaps and some other special chars. Implemented on both client (javascript) and server (PHP connector) sides. NOTE: client-side implementation doesn't impact while simple file upload (when `upload.multiple` set to _false_), so consider it as an extra layer of protection, but rely on server-side implementation.

`uploadPolicy`. Default value _"DISALLOW_ALL"_. takes value "ALLOW_ALL" / "DISALLOW_ALL". If is set to "DISALLOW_ALL", only files with extensions contained in _uploadRestrictions_ array will be allowed. If is set to "ALLOW_ALL", all files will be accepted for upload except for files with extensions contained in `uploadRestrictions`.

`uploadRestrictions`. Array of files extensions. Fix restrictions on upload checking extension files.  


## The _upload_ section

`multiple` Default value _true_. Do enable multiple uploads, rely on [dropzonejs](http://dropzonejs.com/).

`number` Default value _5_. Only used when `multiple` is set to __true__. Maximum number of files to handle on each Upload request.

`overwrite` Default value _false_. If set to _true_, files will be overwritten on uploads if they have same names. If set to _false_, an index will be added.

`imagesOnly` Default value _false_. If set to _true_, only images are accepted for upload.

`fileSizeLimit` Default value _16_.  File size limit for HTML5 and connector file size check. In MB. If set to _auto_ `fileSizeLimit` is estimated by connector itself.


## The _exclude_ section

`unallowed_files` Array of files excluded from listing.

`unallowed_folders` Array of folders excluded from listing.

`unallowed_files_REGEXP` Files excluded from listing, using REGEX.

`unallowed_folders_REGEXP` Folders excluded from listing, using REGEX.

## The _images_ section

`imagesExt` Array of accepted images extensions.

`resize`. Contains an associative arrays with 3 entries : `enabled` (takes values _true_ or _false_), `maxWidth` and `maxHeight` (are expressed in pixels). Adjust settings to your needs. By default resize is enabled.

## The _videos_ section

`showVideoPlayer` Default value _true_. Show browser video player?

`videosExt` Array of videos extensions to embed in player.

`videosPlayerWidth` Default value _400_. Videos player width in pixels

`videosPlayerHeight` Default value _222_. Videos player height in pixels

## The _audios_ section

`showAudioPlayer` Default value _true_. Show browser audio player?

`audiosExt` Array of audios extensions to embed in player.

## The _pdfs_ section

`showPdfReader` Default value _true_. Show PDF online ?

`pdfsExt` Array of pdfs extensions to embed in viewer (default are *pdf* and *odp*).

`pdfsReaderWidth` Default value _640_. Videos player width in pixels

`pdfsReaderHeight` Default value _480_. Videos player height in pixels

## The _edit_ section

`enabled` Default value _true_. Enable online edit

`lineNumbers` Default value _true_. Display line numbers into the editor

`lineWrapping` Default value _true_. Enable wrapping into the editor

`codeHighlight`Default value _false_. Enable code highlighter. This feature may slow-down the filemanager.

`theme` Default value _elegant_. Set the editor theme. Available themes are listed [here](https://github.com/servocoder/Filemanager/tree/master/scripts/CodeMirror/theme/) (do not include css extension).

`editExt` Array of files extensions for online edition.

## The _customScrollbar_ section

You can enable the [jquery custom scrollbar plugin](https://github.com/malihu/malihu-custom-scrollbar-plugin) to enhance UI. Notice, that this will decrease FM loading speed.

`enabled` Default value _false_. Enable it by passing the value _true_.

`theme` Default value _true_. Specify the scrollbar theme you want to use. See [available options](http://manos.malihu.gr/repository/custom-scrollbar/demo/examples/scrollbar_themes_demo.html).

`button` Default value _true_. Add buttons to scrollbars (takes value _true_ or _false_).

## The _extras_ section

`extra_js` Default empty array. Array of javascript files to load. For example use this to load tiny_mce_popup.js

`extra_js_async` Default value _true_. Specify if request is asynchronous or not (takes value _true_ or _false_).

## The _icons_ section

`path` Default value _"images/fileicons/"_. Path to icons folder.

`directory` Default value _"_Open.png"_. Default directory icon.

`default` Default value _"default.png"_. Default file icon.
