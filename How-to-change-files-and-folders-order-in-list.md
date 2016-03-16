The `fileSorting` option into [[Filemanager configuration file]] allows user to specify output on ordering files/folders list.

**_Important_** _: note that the Filemanager will always return content on alphabetical order. More option can be set as detailed below :_



## Alphabetical Order : "NAME_*"
* _"NAME_DESC"_ : will organize the list without separating files and folders. It will display both of them in alphabetical order (from Aa to Zz). Numeric will be displayed first. If `fileSorting` option is not given to config file, the _"NAME_DESC"_ settings will apply.

* _"NAME_ASC"_ : will organize the list without separating files and folders. It will display both of them from Zz to Aa, and numeric.

## Separated files and folders 
* _"TYPE_DESC"_ : will organize the list separating files and folders. Files will be displayed first. If `fileSorting` option has _"default"_ value, the _"TYPE_DESC"_ settings will apply.

* _"TYPE_ASC"_ : will organize the list separating files and folders. Folders will be displayed first.

## Ordered on modification dates 
* _"MODIFIED_DESC"_ : will organize the list depending on the modification dates. Elder files/folders will be displayed at the end.

* _"MODIFIED_ASC"_ : will organize the list depending on the modification dates. Elder files/folders will be displayed first.