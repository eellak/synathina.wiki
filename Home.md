

# Installation Process of the Platform SynAthina.gr

SynAthina.gr Project offers the platform in which citizens&#39; groups engaged in improving the quality of life in the city. To achieve that, City of Athens created this Platform, based on the wide known free and open-source Content Management System (CMS) **Joomla**!.It is for publishing web content that allows to developers to build powerful online applications).

## Before you start

### Server environment

Apache Version: 2.4

PHP Version: 5.6

MySQL minimum Version: 5.5

### Apache Settings

In Apache, rewrite module (mod\_rewrite) must be enabled.

### PHP Settings

As Joomla 3.5.0 version requires, the following requirements have to be met in order SynAthina project work:

PHP Version \&gt;= 5.3.10

Magic Quotes GPC Off

Register Globals Off

Zlib Compression Support

XML Support

Database Support: (pdomysql, pdo, sqlite, mysqli) – _We use MySQLi_

MB Language is Default

MB String Overload Off

INI Parser Support

JSON Support

configuration.php file on the Document Root must be writeable

The following php settings are recommended but not required:

Safe Mode  Off

Display Errors  Off

File Uploads  On

Magic Quotes Runtime  Off

Output Buffering  Off

Session Auto Start  Off

Native ZIP support  On

### Project Files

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

### Extensions / Modules/ Plugins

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

### Map Configuration

On the home page of SynAthina you can see the map of Athens, separated by 7 city&#39;s sectors.

In order to make this map fit your area, you have to make the following changes:

The area of the map:

Edit file:

templates/synathina/js/app/map.js

line 17 and 18 for your coordinates, and the lines 9, 11 and 13 for zoom level. Line 13 is one &quot;zoom-out&quot; level, for Browsers wih Width less than 480 pixel.

Create files for your city&#39;s sectors like the ones located in:

templates/synathina/js\_collections/maps/

To change the number and the colours of the city&#39;s sectors, edit file areas.php, line 64. In this file you can define the number of sectors appeared on the map by adding or removing colours, and by editing the part from line 115 to the line 132, you can change the name of files that loads (in our case: $i.&#39;o\_Diamerisma.kml&#39;). If your sectors are not equal to 7, don&#39;t forget to change line 132,  from 7 to the number of your sectors, otherwise generated json will break and the areas will not appear.

To define the exact area of the sector, create files like the files located at:

templates/synathina/js\_collections/maps/

They are in kml format ([http://www.opengis.net/kml/2.2](http://www.opengis.net/kml/2.2))

### System Email Templates

When actions happen on site, that require an email to be send (ex. new team registers, action created etc), SynAthina Platform sends him/her an automated email, and depends on the ocation an e-mail to administrator too. Email Templates located in the main database, in the table called PREFIX\_emails. In the second column you can see the occasion.

## Technical Details

### Components

#### Actions component (com\_actions - front and back end)

Actions Component (com\_actions) is used to the frontend (visitors) and to backend (administrator), and it is used by the users to manage their team Actions (list/ add/ edit/ delete) by using the specified form. Also, visitors can search for actions with different the following criteria:

1. city sector(s)
2. date from-to
3. best practice (suggested actions by Administrator)
4. type of action (ex. health, tourism, culture, solidarity)

By editing the template of this component, located at:

components/com\_actions/views/action/tmpl/default.php

you can change the months(line 51) and other texts of the form to the desired language. Also you can set the link for the kiosk (line 173). Note that this file is also used when administrator wants to edit an action (see line 80).

File:

components/com\_actions/views/actions/tmpl/default.php

has the search form for actions. You can change the the months(line 19) and the texts language here.

#### Calendar stegi-place component (com\_stegihours - back end)



- .Calendar stegi-place component (com\_stegihours - back end)
- .Teams component (com\_teams - back end)
- .Articles module (mod\_articles - front end)
- .Open calls module (mod\_opencall - front end)
- .Actions module (mod\_actions - front end)
- .Teams module (mod\_teams - front end)
- .Slider module (mod\_slider - front end)
- .Tookits module (mod\_toolkits - front end)
- .Stegi-place module (mod\_stegi - front end)



## Updating Process

Even the special care taken in order SynAthina Project to work by using the overwrite functionality that affects only the templat and not the source code of Joomla!, some Core modifications were made, specially the component com\_users, and some language / translation files. It is highly recommend to backup the site before any update, and check if the whole functionality after update is the expected.

## Core Modifications

File:

 /components/com\_users/models/registration.php

has been modified to send email to user and administrator when a new registration happens.

File:

 /components/com\_users/models/profile.php

has been modified to show and edit a team its profile,


