## Deploy

Check out a copy of the RichFilemanager from the repository using Git:

    git clone http://github.com/servocoder/RichFilemanager.git

Or download the archive from Github:
    
https://github.com/servocoder/RichFilemanager/archive/master.zip

You can place the RichFilemanager anywhere within your web serving root directory.

**Important note**: You have to install server-side connector of your favorite language additionally, see below.



## Server-side connector installation

Before v2.4.0 RichFilemanager was configured to provide PHP connector deployed out of the box.
 
Since v2.4.0 PHP connector was moved to [separate repository](https://github.com/servocoder/RichFilemanager-PHP) and have to be installed via composer.

Checkout installation and setup guides for server-side connectors which are going to be installed as additional packages:
 
* [[PHP connector]]
* [[JAVA connector]]
* [[Python 3 Flask connector]]
* [[NodeJS connector]]



## Configuration

1. Make a copy of the [default configuration file](https://github.com/servocoder/RichFilemanager/blob/master/config/filemanager.config.default.json), removing the ".default" from the end of the filename.

2. Make a copy of the [default plugin loader file](https://github.com/servocoder/RichFilemanager/blob/master/config/filemanager.init.js.example), removing the ".example" from the end of the filename.

3. Explore and customize [configuration options](https://github.com/servocoder/RichFilemanager/wiki/Configuration-options) in the created configuration and loader files.

4. Having a look on FAQ - [[Common issues]]



## Security

The RichFilemanager is designed to work without any special configuration but **using it without any configuration is VERY unsafe**.

Check out the description of connector that you use for details:
 
* [[PHP connector]]
* [[JAVA connector]]



## Integration

##### FCKEditor

Open your fckconfig.js file and find the lines which specify what file browser to use for images, links, etc.
Look toward the bottom of the file. You will need to change lines such as this:

```javascript
FCKConfig.ImageBrowser = false;
FCKConfig.ImageBrowserURL = FCKConfig.BasePath + "filemanager/browser/default/browser.html?Type=Image&Connector=../../connectors/" + _FileBrowserLanguage + "/connector." + _FileBrowserExtension;
```

...to this:

```javascript
FCKConfig.ImageBrowser = true;
FCKConfig.ImageBrowserURL = "[Path to Filemanager]/index.html";
```


##### CKEditor 3.x or higher

Set the URL when you configure your instance, like so:

```javascript
CKEDITOR.replace('instancename', {
    filebrowserBrowseUrl: "[Path to Filemanager]/index.html"
    // other configuration options
});
```

If you want to use the **modal dialog mode** (instead of pop-up), please refer to [the dedicated wiki page](https://github.com/servocoder/RichFilemanager/wiki/How-to-open-the-Filemanager-from-CKEditor-in-a-modal-window).


##### TinyMCE (>= 3.0)

Create a Javascript callback function that will open the index.html base page (see URL below for examples)
Add a line like: "file_browser_callback : 'name_of_callback_function'" in the tinyMCE.init command
See http://www.tinymce.com/wiki.php/TinyMCE3x:How-to_implement_a_custom_file_browser for more details.

See also the dedicated wiki page, with TinyMCE 4 sample : https://github.com/servocoder/RichFilemanager/wiki/How-to-use-the-Filemanager-with-tinyMCE-3-or-4