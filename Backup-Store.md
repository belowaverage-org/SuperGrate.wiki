The backup <b>store</b><i> or just "store" when using Super Grate</i> is a directory on a share drive or local drive that "stores" the user profiles after they have been backed-up. Weather you performed a [[full migration]] or just a simple [[profile backup|Backing-up-a-User-Profile]], the data transferred is stored here.

The file structure of the store is as follows:

* Base Folder (Specified in the [[SuperGrate.xml]] or Settings Menu)
    * User Profile GUID Folder (Generic GUID)
        * data: A single file containing the backed-up profile.
        * importedby: A file containing the name of the user who imported the user profile.
        * importedon: A file containing the date of when the profile was imported in [windows file time](https://docs.microsoft.com/en-us/dotnet/api/system.datetimeoffset.tofiletime?view=netframework-4.8).
        * ntaccount: A file containing the name of the user profile that was imported.
        * sid: A file containing the [SID](https://en.wikipedia.org/wiki/Security_Identifier) of the user profile that was imported.
        * source: A file containing the name of the source computer the profile originated from.

An example of the above may look like this below:

* C:\Program Files\Super Suite\Super Grate\STORE (Folder)
    * S-1-5-21-1085031214-1563985344-725345543 (Folder)
        * NTACCOUNT (File)
        * USMT.MIG (File)