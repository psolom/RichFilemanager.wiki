There is 2 ways to restrict upload regarding file extension with a logic similar to [Apache access control](http://httpd.apache.org/docs/2.2/howto/access.html).

By default, [allowed extensions](https://github.com/servocoder/RichFilemanager/blob/master/scripts/filemanager.config.default.json#L38) are listed as an array into `uploadRestrictions` variable.

In _"scripts/filemanager.config.json"_ find the [Security policy section](https://github.com/servocoder/RichFilemanager/wiki/Filemanager-configuration-file#the-security-section) and edit config variables :

```javascript
        "uploadPolicy": "DISALLOW_ALL",
        "uploadRestrictions": [
            "jpg",
            "jpe",
            "jpeg",
            ...
        ]

```

1. Setting _uploadPolicy_ with **DISALLOW_ALL** value means, by default the filemanager won't accept any uploads except for files having extensions mentioned into _uploadRestrictions_ array.
2. Setting _uploadPolicy_ with **ALLOW_ALL** value means, by default the filemanager will accept any type of files for upload except for files having extensions mentioned into _uploadRestrictions_ array.