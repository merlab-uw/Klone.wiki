### rsync

``rsync`` is a handy tool for moving data to/from servers, such as between our local machines and Klone. It copies specified files/folders from one location to another. Additionally, it verifies data integrity after the files have been transferred. 


To move files to Klone, use

``rsync --archive --progress --verbose /local/path/to/file username@klone_IP:/path/to/klone/directory``

Notice that the syntax  is ``FROM_path TO_path``.

To move an entire folder to Klone, first make sure there is no ``/`` at the end of the remote path. Then, navigate to the directory immediately above the one which you are interested in copying and then run the following command:

``rsync --archive --progress --verbose --relative ./directory username@klone_IP:/path/to/klone/directory``

To move files from Klone to your local machine, use

``rsync --archive --progress --verbose username@klone_IP:/path/to/klone/file /path/to/local/directory``

Check out [tutorials on the web for rynsc](https://linuxize.com/post/how-to-use-rsync-for-local-and-remote-data-transfer-and-synchronization/) for more.



