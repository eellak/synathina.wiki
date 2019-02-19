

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



