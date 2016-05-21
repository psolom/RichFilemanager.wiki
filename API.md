Rich Filemanager was designed to make possible a flexible integration with any of server-side programming language via [connectors](https://github.com/servocoder/RichFilemanager/tree/master/connectors).
Each connector should implement methods of this API, described below. You can find some connectors already implemented,
but since many changes have been done recently, **only PHP connector** is the only actual connector currently.


## Connector Location

The entry point is a script at the following location which can respond to HTTP GET requests by returning an appropriate JSON object:

	[path to FileManager]/connectors/[language extension]/filemanager.[language extension]

Rich Filemanager currently includes connectors for PHP, MVC, JSP, lasso, ASP, ASHX, PL and CFM in the following locations:

	PHP: .../connectors/php/filemanager.php
	ASP.NET MVC Framework .../connectors/mvc/FilemanagerController.cs
	JSP: .../connectors/jsp/filemanager.jsp
	lasso: .../connectors/lasso/filemanager.lasso
	ASP: .../connectors/asp/filemanager.asp
	ASHX: .../connectors/ashx/filemanager.asp
	PL: .../connectors/pl/filemanager.pl
	CFM: .../connectors/cfm/filemanager.cfm

As long as a script exists at this location to respond to requests, you may split up the code (external libraries, configuration files, etc.) however you see fit.


## Error Handling

Every response should include two keys specific to error handling: _Error_ and _Code_.
If an error occurs in your script, you may populate these keys with whatever values you feel are most appropriate.
If there is no error, _Error_ should remain empty or null, and _Code_ should be empty, null, or zero (0). Do not use zero for any actual errors.
The following example would be an appropriate response if the connector uses an external file for configuration (recommended), but that file cannot be found:

```json
{
  "Error": "Configuration file missing.",
  "Code":  -1
}
```



# METHODS

Your script should include support for the following methods/functions.
GET requests from Rich Filemanager include a parameter "mode" which will indicate which type of response to return.
Additional parameters will provide other information required to fulfill the request, such as the current directory.


## getinfo

The `getinfo` method returns information about a single file.
Requests with mode "getinfo" will include an additional parameter, "path", indicating which file to inspect.

Example Request:

	[path to connector]?mode=getinfo&path=/userfiles/images/logo.png

Example Response:

```json
{
  "Path": "/userfiles/images/logo.png",
  "Filename": "logo.png",
  "File Type": "png",
  "Thumbnail": "/connectors/[lang]/filemanager.[lang]?mode=getimage&path=%2Flogo.png&time=1463130804&thumbnail=true",
  "Preview": "http://site.com/userfiles/images/logo.png",
  "Protected": 0,
  "Properties": {
    "Date Created": null,
    "Date Modified": "02/09/2007 14:01:06",
    "filemtime": 1360237058,
    "Height": 14,
    "Width": 14,
    "Size": 384
  },
  "Error": "",
  "Code": 0
}
```

The keys are as follows:

	Path: The path to the file. Should match what was passed in the request.

	Filename: The name of the file, i.e., the last part of the path.

	File Type: The file extension, "dir" if a directory, or "txt" if missing/unknown.

	Thumbnail: Path to an image thumbnail. If the file is an image that can be displayed in a web browser (i.e., gif, jpg, or png), you should return the path to the image. Otherwise, check to see if there is a matching file icon based on the file extension, constructing the path like so:
	
		Directories: images/fileicons/_Open.png		
		Files: images/fileicons/[extension].png		
		Unknown: images/fileicons/default.png
		
	Preview: Path or full URL (depends on viewer) to a file that supposed to be displayed with one of viewers:
	
	    ViewerJS, HTML5 audio/video: local path to file
	    Google Docs Viewer: absolute full URL to file  
		
	Protected: Indicates if the file has some reading / writing restrictions. If not, set to 0. Else set to 1. 
	
	Properties: A nested JSON object containing specific properties of the file.
	
		Date Created: The file's creation date, if available.
		Date Modified: The file's modification date, if available.
		filemtime: The file's modification timestamp, if available.
		Height: If an image, the height in pixels.
		Width: If an image, the width in pixels.
		Size: The file size in bytes.
	
	Capabilities (optional): You can limit the operation buttons shown for a specific file. It is an array containing ['select','delete','rename','download'] (for all capabilities), or [] (for no capabilities). If not present, all capabilities are enabled.
	
	Error: An error message, or empty/null if there was no error.
	
	Code: An error code, or 0 if there was no error.


## getfolder

The `getfolder` method returns an array of file and folder objects representing the contents of the given directory (indicated by a "path" parameter). It should call the `getinfo` method to retrieve the properties of each file. "Preview" property may be omitted for the current method.
Optionally a "type" parameter can be specified to restrict returned files (depending on the connector). If a "type" parameter is given for the main index.html URL, the same parameter value is reused and passed to getfolder. This can be used for example to only show image files in a file system tree.

Example Request:

	[path to connector]?mode=getfolder&path=/UserFiles/Image/&getsizes=true&type=images

Example Response:

```json
{
  "/userfiles/audio.mp3": {
    "Path": "/userfiles/audio.mp3",
    "Filename": "audio.mp3",
    "File Type": "mp3",
    "Thumbnail": "/images/fileicons/mp3.png",
    "Protected": 0,
    "Properties": {
      "Date Created": null,
      "Date Modified": "05/05/2016 11:38:42",
      "filemtime": 1462441126,
      "Height": 0,
      "Width": 0,
      "Size": 384
    },
    "Error": "",
    "Code": 0
  },
  "/userfiles/images/logo.png": {
    "Path": "/userfiles/images/logo.png",
    "Filename": "logo.png",
    "File Type": "png",
    "Thumbnail": "/connectors/[lang]/filemanager.[lang]?mode=getimage&path=%2Flogo.png&time=1463130804&thumbnail=true",
    "Protected": 0,
    "Properties": {
      "Date Created": null,
      "Date Modified": "05/05/2016 11:38:42",
      "filemtime": 1462441126,
      "Height": 14,
      "Width": 14,
      "Size": 384
    },
    "Error": "",
    "Code": 0
  },
  "/userfiles/folder/": {
    "Path": "/userfiles/folder/",
    "Filename": "folder",
    "File Type": "dir",
    "Thumbnail": "images/fileicons/_Open.png",
    "Properties": {
      "Date Created": null,
      "Date Modified": "05/05/2016 11:38:42",
      "filemtime": 1462441126,
      "Height": 0,
      "Width": 0,
      "Size": 0
    },
    "Error": "",
    "Code": 0
  }
}
```

Each key in the array is the path to an individual item, and the value is the file object for that item.


## add

The `add` method adds the uploaded file to the specified path. Unlike the other methods, this method must return its JSON response wrapped in an HTML `<textarea>`, so the MIME type of the response is text/html instead of text/plain. The upload form in the File Manager passes the current path as a POST param along with the uploaded file. The response includes the path as well as the name used to store the file. The uploaded file's name should be safe to use as a path component in a URL, so URL-encoded at a minimum.

Example Response:

```json
{
  "Path": "/userfiles/images/",
  "Name": "new_logo.png",
  "Error": "",
  "Code": 0
}
```


## addfolder

The `addfolder` method creates a new directory on the server within the given path.

Example Request:

	[path to connector]?mode=addfolder&path=/userfiles/&name=new%20logo.png

Example Response:

```json
{
  "Parent": "/userfiles/",
  "Name": "new_logo.png",
  "Error": "",
  "Code": 0
}
```


## rename

The `rename` method renames the item at the path given in the "old" parameter with the name given in the "new" parameter and returns an object indicating the results of that action.

Example Request:

	[path to connector]?mode=rename&old=/userfiles/images/logo.png&new=id.png

Example Response:

```json
{
  "Old Path": "/a_folder_renamed/thisisareallylongincrediblylongfilenamefortesting.txt",
  "Old Name": "thisisareallylongincrediblylongfilenamefortesting.txt",
  "New Path": "/a_folder_renamed/a_renamed_file",
  "New Name": "a_renamed_file",
  "Error": "",
  "Code": 0
}
```


## move

The `move` method move "old" file or directory to specified "new" directory. It is possible to specify absolute path from fileRoot dir or relative path from "old" item. "root" value is mandatory to secure that relative paths don't get above fileRoot.

Example Request: Move file
	
	[path to connector]?mode=move&old=/uploads/images/original/Image/logo.png&new=/moved/&root=/uploads/images/

Example Response:

```json
{
  "Old Path": "/uploads/images/original/Image/",
  "Old Name": "logo.png",
  "New Path": "/uploads/images/moved/",
  "New Name": "logo.png",
  "Error": "",
  "Code": 0
}
```

Example Request: Move directory to not existing directory (will be created)
	
	[path to connector]?mode=move&old=/uploads/images/original/Image&new=../new_dir/&root=/uploads/images/

Example Response:

```json
{
  "Old Path": "/uploads/images/original/",
  "Old Name": "Image",
  "New Path": "/uploads/new_dir/",
  "New Name": "Image",
  "Error": "",
  "Code": 0
}
```


## replace

The `replace` method allow the user to replace a specific file whatever the new filename - at least, the new file should have the same extension the original has. The old file is automatically overwritten. Unlike the other methods, this method must return its JSON response wrapped in an HTML `<textarea>`, so the MIME type of the response is text/html instead of text/plain. The *dynamic* upload form in the File Manager passes the current file path as a POST param along with the uploaded file. The response includes the path as well as the name used to store the file.

Example Response:

```json
{
  "Path": "/userfiles/images/",
  "Name": "new_logo.png",
  "Error": "",
  "Code": 0
}
```


## editfile

The `editfile` method returns the content of a given file (passed as parameter). It gives the user the ability to edit a file online (extensions are specified in configuration file). Handled as GET request.

Example request:

	[path to connector]?mode=editfile&path=/userfiles/MyFolder/myfile.txt

Example Response:

```json
{
  "Path": "/userfiles/MyFolder/myfile.txt",
  "Content": "Content":"Lorem ipsum dolor sit amet, consectetur adipiscing elit.\r\n\Phasellus eu erat lorem.\r\n\r\n\Bye!",
  "Error": "",
  "Code": 0
}
```


## savefile

The `save` method will overwrite the content of the current file. The edit form in the File Manager passes the mode (as `savefile`), path of the current file and the content as POST parameters.

Example Response:

```json
{
  "Path": "/userfiles/MyFolder/myfile.txt",
  "Error": "",
  "Code": 0
}
```


## delete

The `delete` method deletes the item at the given path.

Example Request:

	[path to connector]?mode=delete&path=/userfiles/images/logo.png

Example Response:

```json
{
  "Path": "/userfiles/images/logo.png",
  "Error": "",
  "Code": 0  
}
```


## summarize

The `summarize` method serves to display storage (root path) summarize info:
* Total size used (in Bytes)
* Number of files
* Number of folders (optional)

Example Request:

	[path to connector]?mode=summarize
	
Example Response:

```json
{
  "Size": 25167913,
  "Files": 25,
  "Folders": 4,
  "Error": "",
  "Code": 0  
}
```


## getimage

The `getimage` method serves the requested image for displaying. The image path is passed through the `path` parameter. If `thumbnail=true` parameter is passed, the method will return an image thumbnail. An extra parameter such as UNIX time can be added to the URL to prevent cache issue.

Example Request:

	[path to connector]?mode=getimage&path=/userfiles/new%20logo.png&thumbnail=true


## download

The `download` method serves the requested file to the user. We currently use a MIME type of "application/x-download" to force the file to be downloaded rather than displayed in a browser. In the future we may make exceptions for specific file types that often have in-browser viewers such as PDF's and various movie formats (Flash, Quicktime, etc.).

Example Request:

	[path to connector]?mode=download&path=/userfiles/new%20logo.png


## readfile (optional)

The `readfile` method outputs the content of requested file to browser. Intended to use when it's not possible to get file by direct URL (e.g. protected file). Initially implemented for viewing audio/video/docs/pdf and other files hosted on AWS S3 remote server.

Example Request:

	[path to connector]?mode=readfile&path=/userfiles/manual.pdf
