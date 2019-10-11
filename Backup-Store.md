The backup <b>store</b><i> or just "store" when using Super Grate</i> is a directory on a share drive or local drive that "stores" the user profiles after they have been backed-up. Weather you performed a [[full migration]] or just a simple [[profile backup|Backing-up-a-User-Profile]], the data transferred is stored here.

The file structure of the store is as follows:

* Base Folder (Specified in the [[SuperGrate.xml]] or Settings Menu)
    * User Profile SID Folder (Secure Identifier)
        * NTACCOUNT: A file containing the username contained in the MIG file.
        * USMT.MIG: A single file containing the backed-up profile.

An example of the above may look like this below:

* C:\Program Files\Super Suite\Super Grate\STORE (Folder)
    * S-1-5-21-1085031214-1563985344-725345543 (Folder)
        * NTACCOUNT (File)
        * USMT.MIG (File)