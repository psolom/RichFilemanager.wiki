The Filemanager uses now a JSON file for sharing configuration between the client-side (javascript part) and the server-side (connector part).

The Filemanager is highly customizable by changing vars values into config files. It is organized in sections.

The default configuration file is visible from code source repository : https://github.com/servocoder/RichFilemanager/blob/master/scripts/filemanager.config.default.json

*For more information on Filemanager setup, see also [[Specify user folder, configuration cases]]*


## The _options_ section

`culture` - Default value _"en"_. Set culture to display localized messages. Available languages are listed in [languages folder](https://github.com/servocoder/RichFilemanager/tree/master/scripts/languages).

`lang` - Default value _"php"_. Set this to the server side language you wish to use. Available values: php, jsp, lasso, asp, cfm, ashx, asp, pl.

`theme` - Default value _"flat-dark"_. 4 themes are available in the package: `default`, `flat-dark`, `flat-turquoise` and `flat-oil`. You can create your own theme, simply by [following instructions](https://github.com/servocoder/RichFilemanager/wiki/Create-your-own-theme).

`defaultViewMode` - Default value _"grid"_. Set default view mode : 'grid' or 'list'

`localizeGUI` - Default value _true_. Append localized text in GUI. Set to `false` if you want to set values manually into the HTML file.

`showFullPath` - Default value _false_. Display full path or not.

`showTitleAttr` - Default value _false_. Display title attributes on mouse hover (main panel only).

`browseOnly` - Default value _false_. Allow users to browse only. Prevent upload/dowload and others interactions.

`showConfirmation` - Default value _true_. Do show a confirmation message after running actions.

`showThumbs` - Default value _true_. Show image previews in grid/list views.

`searchBox` - Default value _true_. Display search box on the bottom (left) to let user filter results on special files.

`listFiles` - Default value _true_. Display files in left column (filetree). If set to _false_, will display only folders.

`fileSorting` - Default value _"NAME_ASC"_. Sorting files criteria. See [specific page](https://github.com/servocoder/RichFilemanager/wiki/How-to-change-files-and-folders-order-in-list) for available values.

`folderPosition` - Default value _"bottom"_. Position of folders in files/folders list. Takes value "bottom" or "top".

`quickSelect` - Default value _false_. Select file on main listing - avoid an extra click.

`charsLatinOnly` - Default value _false_. Deny non-latin characters in file/folder names. Transliteration attempt can be made depending on connector's implementation (PHP requires INTL extension installed), otherwise all non-latin characters will be stripped.

`splitterWidth` - Default left column width in pixel. Default to _200_ (should be set as numeric value).

`splitterMinWidth` - Default left column width in pixel. Default to _200_ (should be set as numeric value).

`dateFormat` - Default value _"d M Y H:i"_. Format of the date to display, related to connector. For example see date function page for PHP : http://www.php.net/manual/en/function.date.php 

`serverRoot` - Default value _true_. By default, the application will search *fileRoot* folder under server root folder. If `fileRoot` is set to _false_, `serverRoot` value is not interpreted by the filemanager -always _true_.

`fileRoot` - Default value _false_. The application will determine the path itself. Can be overwritten, to display a specific folder under server root or a folder not located under Server root directory. If used with `serverRoot` set to _true_, do not provide initial slash to `fileRoot` value.

`fileConnector` - Default value _"/connectors/(options.lang)/filemanager.(options.lang)"_. Path to server-side connector script. By default the application will determine it based on `lang` option. For PHP language it would be: _/connectors/php/filemanager.php_. Can be overwritten to your own connector script path.
 
`fileRootSizeLimit` - Default value _false_. The maximum allowed root folder total size (in Bytes). If set to _false_, no size limitations applied.

`baseUrl` - Default value _false_. The application will determine the path itself. Can be overwritten, to display a folder not located under Server root directory.

`capabilities` - Take an array as value. By default, all capabilities handled by the application are available : _["select", "upload", "download", "rename", "move", "replace", "delete"]_. You can restrict it by suppressing some of them. 

`logger` - Default value _false_. If set to _true_ the filemanager will log server-side action into _/tmp/filemanager.log_ file by default. If you want to change the default file path , **add the key `logfile`** to the JSON file with the desired value - for example : `"logfile": "C:/filemanager_log.txt"`

`plugins` - Plugins to init. Implementation not completed yet.



## The _security_ section

`allowFolderDownload` - Default value is _false_. Allow users to download a Zip archive of a specific folder and contents (including subfolders).

`allowChangeExtensions` - Default value is _false_. Allow users to change extension when renaming files.

`allowNoExtension` - Default value is _false_. If set to _true_, allow users to upload file with no extension.

`normalizeFilename` - Default value is _true_. Sanitize file/folder name, replaces gaps and some other special chars. Implemented on both client-side (javascript) and server-side (PHP connector). **_Important_**: client-side implementation doesn't impact while file uploading, so consider it as an extra layer of protection, but rely on server-side implementation.

`uploadPolicy` - Default value _"DISALLOW_ALL"_. Takes value "ALLOW_ALL" / "DISALLOW_ALL". If is set to "DISALLOW_ALL", only files with extensions contained in _uploadRestrictions_ array will be allowed. If is set to "ALLOW_ALL", all files will be accepted for upload except for files with extensions contained in `uploadRestrictions`.

`uploadRestrictions` - Array of files extensions. Fix restrictions on upload checking extension files.



## The _exclude_ section

`unallowed_files` - Array of files excluded from listing.

`unallowed_folders` - Array of folders excluded from listing.

`unallowed_files_REGEXP` - Files excluded from listing, using REGEX.

`unallowed_folders_REGEXP` - Folders excluded from listing, using REGEX.



## The _upload_ section

`multiple` - Default value _true_. Do enable multiple uploads, rely on [jQuery-File-Upload](https://github.com/blueimp/jQuery-File-Upload).

`paramName` - Default value _"files"_. The parameter name for the file form data (the request argument name). See [details](https://github.com/blueimp/jQuery-File-Upload/wiki/Options#paramname).

`chunkSize` - Default value _false_. To upload large files in smaller chunks, set this option to a preferred chunk size (in Bytes). If set to _false_, files will be uploaded as a whole. See [details](https://github.com/blueimp/jQuery-File-Upload/wiki/Options#maxchunksize).

`numberOfFiles` - Default value _5_. Maximum number of files to be processed per each multiple upload process. Only used when `multiple` is set to __true__. See [details](https://github.com/blueimp/jQuery-File-Upload/wiki/Options#maxnumberoffiles).

`fileSizeLimit` - Default value _16000000_ (16 MB). The maximum allowed file size (in Bytes). If set to _false_, no size limitations applied. See [details](https://github.com/blueimp/jQuery-File-Upload/wiki/Options#maxfilesize).

`overwrite` - Default value _false_. If set to _true_, files will be overwritten on uploads if they have same names. If set to _false_, an index will be added.

`imagesOnly` - Default value _false_. If set to _true_, only images are accepted for upload.



## The _images_ section

`imagesExt` - Array of accepted images extensions.


__`main`__ subsection. Uploaded image settings. To disable resize set both `maxWidth` and `maxHeight` to _false_.

`main.autoOrient` - Default value _true_. Automatically rotate images based on EXIF meta data.

`main.maxWidth` - Default value _1280_. Resize maximum width in pixels. Takes integer values or _false_.

`main.maxHeight` - Default value _1024_. Resize maximum height in pixels. Takes integer values or _false_.


__`thumbnail`__ subsection. Thumbnail creation settings of uploaded image.

`thumbnail.enabled` - Default value _true_. Generate thumbnails using PHP to increase performance on listing directory.

`thumbnail.cache` - Default value _true_. If set to _false_, it will generate thumbnail each time the image is requested. Decreased performance.

`thumbnail.dir` - Default value *_thumbs/*. Folder to store thumbnails, invisible via filemanager. If you want to make it visible, just remove it from `unallowed_files` configuration option.

`thumbnail.crop` - Default value _true_. Crop thumbnails. Set dimensions below to create square thumbnails of a particular size.

`thumbnail.maxWidth` - Default value _64_. Maximum crop width in pixels.

`thumbnail.maxHeight` - Default value _64_. Maximum crop height in pixels.



## The _videos_ section

`showVideoPlayer` - Default value _true_. Show browser video player?

`videosExt` - Array of videos extensions to embed in player.

`videosPlayerWidth` - Default value _400_. Videos player width in pixels

`videosPlayerHeight` - Default value _222_. Videos player height in pixels



## The _audios_ section

`showAudioPlayer` - Default value _true_. Show browser audio player?

`audiosExt` - Array of audios extensions to embed in player (default are *ogg*, *mp3*, *wav*).



## The _pdfs_ section

`showPdfReader` - Default value _true_. Show PDF preview.

`pdfsExt` - Array of extensions to embed in viewer (default are *pdf*, *odt*, *odp*, *ods*).

`pdfsReaderWidth` - Default value _640_. Viewer width in pixels.

`pdfsReaderHeight` - Default value _480_. Viewer height in pixels.



## The _docs_ section

`showGoogleViewer` - Default value _true_. Enable Google Docs Viewer.

`docsExt` - Array of extensions to embed in viewer (default are *doc*, *docx*, *xls*, *xlsx*, *ppt*, *pptx*).

`docsReaderWidth` - Default value _640_. Viewer width in pixels.

`docsReaderHeight` - Default value _480_. Viewer height in pixels.



## The _edit_ section

`enabled` - Default value _true_. Enable online edit

`lineNumbers` - Default value _true_. Display line numbers into the editor

`lineWrapping` - Default value _true_. Enable wrapping into the editor

`codeHighlight` - Default value _false_. Enable code highlighter. This feature may slow-down the filemanager.

`theme` - Default value _elegant_. Set the editor theme. Available themes are listed [here](https://github.com/servocoder/RichFilemanager/tree/master/scripts/CodeMirror/theme/) (do not include css extension).

`editExt` - Array of files extensions for online edition (default are *txt*, *csv*).



## The _customScrollbar_ section

You can enable the [jquery custom scrollbar plugin](https://github.com/malihu/malihu-custom-scrollbar-plugin) to enhance UI. Notice, that this will decrease FM loading speed.

`enabled` - Default value _false_. Enable it by passing the value _true_.

`theme` - Default value _true_. Specify the scrollbar theme you want to use. See [available options](http://manos.malihu.gr/repository/custom-scrollbar/demo/examples/scrollbar_themes_demo.html).

`button` - Default value _true_. Add buttons to scrollbars (takes value _true_ or _false_).



## The _extras_ section

`extra_js` - Default empty array. Array of javascript files to load. For example use this to load tiny_mce_popup.js

`extra_js_async` - Default value _true_. Specify if request is asynchronous or not (takes value _true_ or _false_).



## The _icons_ section

`path` - Default value _"images/fileicons/"_. Path to icons folder.

`directory` - Default value _"_Open.png"_. Default directory icon.

`default` - Default value _"default.png"_. Default file icon.
