The following components and plugins are used by SynAthina:

- .Dizi images gallery component – Adds Feature image to posts
- .JCE editor component – Visual editor for content
- .Attachments component - Allows files to be uploaded and attached to content
- .Admin Exile plugin – Enhanced security for Administration section

The following components and modules made specialy for SynAthina Project:

- .Actions component (com\_actions - front and back end)
- .Calendar stegi-place component (com\_stegihours - back end)
- .Teams component (com\_teams - back end)
- .Articles module (mod\_articles - front end)
- .Open calls module (mod\_opencall - front end)
- .Actions module (mod\_actions - front end)
- .Teams module (mod\_teams - front end)
- .Slider module (mod\_slider - front end)
- .Tookits module (mod\_toolkits - front end)
- .Stegi-place module (mod\_stegi - front end)

## Installation

Copy the files from git on your web server, make sure that you have correct files and directories system owner (usualy web server task owner), and setup the right permissions as Joomla.org suggests ( [https://docs.joomla.org/Verifying\_permissions](https://docs.joomla.org/Verifying_permissions) ).

Create two mysql Databases using the included .sql files.

Edit  configuration.php and replace the example values of databases and file paths, and any other value you need (ex. debuging value to activate the debuging mode of Joomla, etc)

After that, your site sould be up and running!