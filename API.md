Rich Filemanager was designed to make possible a flexible integration with any of server-side programming language via [connectors](https://github.com/servocoder/RichFilemanager/tree/master/connectors).
Each connector should implement methods of this API, described below. You can find some connectors already implemented,
but since many changes have been done recently, **only PHP connector** is the only actual connector currently.
All API methods implement JSON API standard, follow http://jsonapi.org/ for details.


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


## Response object structure

The response for each API [action](#actions) should implement JSON API [Document Structure](http://jsonapi.org/format/#document-structure).
Most of API actions are supposed to provide data for files and/or folders in a response, which are represented as an [Resource Object](http://jsonapi.org/format/#document-resource-objects)
(hereinafter referred to "**object**"). File and folder objects are slightly different. Look at the following examples.

Example of **FILE** object:

```json
{
    "id": "/images/logo.png",
    "type": "file",
    "attributes": {
        "name": "logo.png",
        "extension": "png",
        "path": "/rfm/userfiles/images/logo.png",
        "protected": 0,
        "created": "18 Aug 2016 17:09",
        "modified": "20 Aug 2016 19:21",
        "timestamp": 1471713699,
        "height": 1024,
        "width": 768,
        "size": "162314"
    }
}
```

Example of **FOLDER** object:

```json
{
    "id": "/images/",
    "type": "folder",
    "attributes": {
        "name": "images",
        "path": "/rfm/userfiles/images/",
        "protected": 0,
        "created": "02 Sep 2016 10:42",
        "modified": "19 Oct 2016 00:24",
        "timestamp": 1476829464
    }
}
```

The keys are as follows:

	(string) "id" - File/folder path relative to the user storage folder, which is "userfiles" by default.
	(string) "type" - Type of the object to return. There are three types at the moment: ("file", "folder", "summary").
	(object) "attributes" - Represents list of attributes specific to the particular response object "type".

    Most common "attributes":
    
    (string)  "name" - Object's name without path.
    (string)  "extension" - Object's extension (file specific).
    (string)  "path" - Object's path relative to the [document root folder](https://ru.godaddy.com/help/what-is-my-websites-root-directory-9123). Used for building absolute path to preview images and media files. Note that connector path will be used instead of absolute path if "path" is empty.
    (integer) "protected" - Indicates if object has any read/write restrictions. If not, set to 0. Else set to 1.
    (string)  "created" - Object's creation date, if available. Else empty string.
    (string)  "modified" - Object's modification date, if available. Else empty string.
    (integer) "timestamp" - Object's modification timestamp, if available. Else empty string.
    (integer) "height": If an image, the height in pixels. Else 0.
    (integer) "width" - If an image, the width in pixels. Else 0.
    (string)  "size" - Object's size in bytes.

    Optional:
    
    (array)   "capabilities" - List of allowed actions for the particular object. See `capabilities` option in [[Filemanager configuration file]] for details.

**_Important_**: The "id" and "path" parameters of **FOLDER** object should end with trailing slash.


## ACTIONS

All requests from Rich Filemanager include a "mode" parameter that indicates which action method should be invoked.
Additional parameters will provide other information required to fulfill the request.
Your script should include support for the following methods/functions.


###GET getfile

Provides data for a single file.

**Method** - GET

Parameter | Description
------------ | -------------
mode | Contains "getfile" value.
path | File relative path to retrieve data object for it.

Endpoint example:

    GET [path to connector]?mode=getfile&path=/images/logo.png

Example Request:

```json
{
  "mode": "getfile",
  "path": "/images/logo.png"
}
```

Example Response:

```json
{
    "data": {
        "id": "/images/logo.png",
        "type": "file",
        "attributes": {
            "name": "logo.png",
            "extension": "png",
            "path": "/rfm/userfiles/images/logo.png",
            "protected": 0,
            "created": "18 Aug 2016 17:09",
            "modified": "20 Aug 2016 19:21",
            "timestamp": 1471713699,
            "height": 1024,
            "width": 768,
            "size": "162314"
        }
    }
}
```

###GET getfolder 

Provides list of file and folder objects contained in a given directory.

**Method** - GET

Parameter | Description
------------ | -------------
mode | Contains "getfolder" value.
path | Folder relative path to read its contents.
type | _(optional)_ Can be specified to restrict returned contents, for example to show only image files in a file system tree.

Endpoint example:

    GET [path to connector]?mode=getfolder&path=/&type=images

Request example:

```json
{
  "mode": "getfolder",
  "path": "/",
  "type": "images"
}
```

Response example:

```json
{
    "data": [
        {
            "id": "/logo.png",
            "type": "file",
            "attributes": {
                "name": "logo.png",
                "extension": "png",
                "path": "/rfm/userfiles/logo.png",
                "protected": 0,
                "created": "18 Aug 2016 17:09",
                "modified": "20 Aug 2016 19:21",
                "timestamp": 1471713699,
                "height": 1024,
                "width": 768,
                "size": "162314"
            }
        },
        {
            "id": "/audio.mp3",
            "type": "file",
            "attributes": {
                "name": "audio.mp3",
                "extension": "mp3",
                "path": "/rfm/userfiles/audio.mp3",
                "protected": 0,
                "created": "18 Aug 2016 17:09",
                "modified": "20 Aug 2016 19:21",
                "timestamp": 1462441126,
                "height": 0,
                "width": 0,
                "size": "4387104"
            }
        },
        {
            "id": "/images/",
            "type": "folder",
            "attributes": {
                "name": "images",
                "path": "/rfm/userfiles/images/",
                "protected": 0,
                "created": "02 Sep 2016 10:42",
                "modified": "19 Oct 2016 00:24",
                "timestamp": 1476829464
            }
        }
    ]
}
```


### addfolder - GET

The `addfolder` method creates a new directory on the server within the given path.

Example Request:

```json
{
  "mode": "addfolder",
  "path": "/",
  "name": "new_folder"
}
```

Example Response:

```json
{
  "Parent": "/",
  "Name": "newfolder",
  "Error": "",
  "Code": 0
}
```


## upload - POST

The `upload` method uploads the file to the specified path.
Upload form in the Rich Filemanager passes the current path as a POST param along with the uploaded file.
The name of the form element is defined by `upload`.`paramName` option in [[Filemanager configuration file]] ("files[]" by default).

Example Request:

```json
{
  "mode": "upload",
  "currentpath": "/images/"
}
```

Example Response:
See example for [getfile](#get-getfile) action.


## rename - GET

The `rename` method renames the item at the path given in the "old" parameter with the name given in the "new" parameter and returns an object indicating the results of that action.

Example Request:

```json
{
  "mode": "rename",
  "old": "/images/logo.png",
  "new": "newlogo.png"
}
```

Example Response:

```json
{
  "Old Path": "/images/logo.png",
  "Old Name": "logo.png",
  "New Path": "/images/newlogo.png",
  "New Name": "newlogo.png",
  "Error": "",
  "Code": 0
}
```


## move - GET

The `move` method move "old" file or directory to specified "new" directory.
It is possible to specify absolute path from fileRoot dir or relative path from "old" item.
"root" value is mandatory to secure that relative paths don't get above fileRoot.

MOVE FILE:

Example Request:

```json
{
  "mode": "move",
  "old": "/images/original/logo.png",
  "new": "/images/moved/"
}
```

Example Response:

```json
{
  "Old Path": "/uploads/images/original/",
  "Old Name": "logo.png",
  "New Path": "/uploads/images/moved/",
  "New Name": "logo.png",
  "Error": "",
  "Code": 0
}
```


MOVE DIRECTORY - no filename in "old" request param:

Example Request:

```json
{
  "mode": "move",
  "old": "/images/",
  "new": "/shared/"
}
```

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


## replace - POST

The `replace` method allow the user to replace a specific file whatever the new filename - at least, the new file should have the same extension the original has.
The old file is automatically overwritten. Unlike the other methods, this method must return its JSON response wrapped in an HTML `<textarea>`, so the MIME type of the response is text/html instead of text/plain.
The *dynamic* upload form in the File Manager passes the current file path as a POST param along with the uploaded file. The response includes the path as well as the name used to store the file.

Example Request:

```json
{
  "mode": "replace",
  "newfilepath": "/file_to_replace.txt"
}
```

Example Response:
See https://github.com/blueimp/jQuery-File-Upload/wiki/JSON-Response


## editfile - GET

The `editfile` method returns the content of a given file (passed as parameter). It gives the user the ability to edit a file online (extensions are specified in configuration file). Handled as GET request.

Example Request:

```json
{
  "mode": "editfile",
  "path": "/editable.txt"
}
```

Example Response:

```json
{
  "Path": "/editable.txt",
  "Content": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.\r\n\Phasellus eu erat lorem.\r\n\r\n\Bye!",
  "Error": "",
  "Code": 0
}
```


## savefile - POST

The `savefile` method will overwrite the content of the current file.
The edit form in the Rich Filemanager passes the mode parameter, path of the current file and the content to save to file.

Example Request:

```json
{
  "mode": "savefile",
  "path": "/editable.txt",
  "content": "Lorem ipsum dolor sit amet, consectetur adipiscing elit."
}
```

Example Response:

```json
{
  "Path": "/editable.txt",
  "Error": "",
  "Code": 0
}
```


## delete - GET

The `delete` method deletes the item at the given path.

Example Request:

```json
{
  "mode": "delete",
  "path": "/images/logo.png"
}
```

Example Response:

```json
{
  "Path": "/images/logo.png",
  "Error": "",
  "Code": 0  
}
```


## summarize - GET

The `summarize` method serves to display storage (root path) summarize info:
* Total size used (in Bytes)
* Number of files
* Number of folders (optional)

Example Request:

```json
{
  "mode": "summarize"
}
```
	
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


## getimage - GET

The `getimage` method serves the requested image for displaying.
The image path is passed through the `path` parameter. If the `thumbnail` parameter is passed, the method should return an image thumbnail, not the original image.

Example Request:

```json
{
  "mode": "getimage",
  "path": "/images/logo.png",
  "thumbnail": "true"
}
```

Response is a body content of the requested image.


## download - GET

The `download` method serves the requested file to the user.
Rich Filemanager performs two requests for the `download` method:
1) Ajax GET request to perform all checks and validation. You have to  
Implementation of this method should differentiate ajax requests 

The download will make two requests, the first one will need only a success response if the file exists, the second will contain the force=true query parameter, and this request is when you actually return the file.

Example Request:

```json
{
  "mode": "download",
  "path": "/images/logo.png"
}
```

Response is a body content of the requested file.


## readfile - GET

The `readfile` method outputs the content of requested file to browser.
Intended to read file requested via connector path (not absolute path), for files located outside [document root folder](https://ru.godaddy.com/help/what-is-my-websites-root-directory-9123) or hosted on remote server.

Example Request:

```json
{
  "mode": "readfile",
  "path": "/manual.pdf"
}
```

Response is a body content of the requested file.


# ERRORS

Response for errors should implement base format of http://jsonapi.org/format/#errors
The following example would be an appropriate response for common server error:

```json
{
    "errors": {
        "id" => "server",
        "code" => "500",
        "title" => "Server error."
    }
}
```
