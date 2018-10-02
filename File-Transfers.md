### Transferring data to/from Mox (Hyak) with ```rsync```

```rsync``` is a file transfer program. It copies specified files/folders from one location to another. Additionally, it verifies data integrity after the files have been transferred. This feature is critical, due to the large file sizes we frequently work with.

_It is highly recommended to initiate _all_ transfers via Mox! Doing so eliminates the need for two-factor authentication for each transfer._

#### Copy files from Mox:

- ```rsync --archive --progress --verbose /path/to/local/file username@computer_name:/path/to/remote/directory```

#### Copy entire folder from Mox:

Navigate to the directory immediately above the one which you are interested in copying and then run the following command):

- - ```rsync --archive --progress --relative --verbose ./directory_to_copy username@computer_name:/path/to/remote/directory```