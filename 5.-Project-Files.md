Download SynAthina web site files from the github repository, through web or &quot;git&quot; command:

[https://github.com/daemsa/synathina/](https://github.com/daemsa/synathina/)

git clone [https://github.com/daemsa/synathina/](https://github.com/daemsa/synathina/)

#### Configuration

The file configuration.php holds configuration settings of Joomla and some extra settings used by SynAthina Project. Since SynAthina uses a second database for some of its data, there are connection settings defined in the file. Finally, the path for saving uploaded images from activities is defined too.

You have to edit it, to meet your environment and needs.

### Databases

In the directory &quot;database&quot; you will find two .sql files, who have the MySQL database structure and some example data: **synathina01.sql** and **synathina02.sql**

#### synathina01.sql

This is the main database. There are 18 tables more than default installation of 3.5.0, who are used mostly by 4 extra components and plugins and 10 extra components and modules that created specially for SynAthina project.

The extra tables are:

PREFIX\_attachments

PREFIX\_di\_images

PREFIX\_di\_images\_sizes

PREFIX\_donations\_counter

PREFIX\_emails

PREFIX\_municipality\_services

PREFIX\_newsletters

PREFIX\_plg\_system\_adminexile

PREFIX\_plg\_system\_adminexile\_tmpwhitelist

PREFIX\_stegi

PREFIX\_stegihours

PREFIX\_team\_activities

PREFIX\_team\_donation\_types

PREFIX\_team\_files

PREFIX\_team\_photos

PREFIX\_team\_types

PREFIX\_teams

PREFIX\_wf\_profiles

#### synathina02.sql

This database contains two tables and in these are stored the actions that happen around the city:

PREFIX\_actions

PREFIX\_actions\_en
