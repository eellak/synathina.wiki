```php
<?php
class JConfig {
	public $offline = '0';
	public $offline_message = 'This site is down for maintenance.<br />Please check back again soon.';
	public $display_offline_message = '1';
	public $offline_image = '';
	public $sitename = 'SynAth';
	public $editor = 'tinymce';
	public $captcha = '0';
	public $list_limit = '20';
	public $access = '1';
	public $debug = '3'; // This shows the Core Debug Console on the bottom of the site. Set it to 0 in production enviroment.
	public $debug_lang = '0';
	public $dbtype = 'mysqli';
	public $host = 'localhost';
	public $user = 'DBUSER';
	public $password = 'DBPASSWORD';
	public $db = 'MAINDB';
	public $dbprefix = 'PREFIX_';  // replace 'PREFIX' with something random. Keep th ending character "_" . 
	
/* 
 * The following settings are for the second DB that holds the actions data	(Greek and English language)
 */
	public $common_host = "localhost" ;
	public $common_user = "DBUSER" ;
	public $common_password = "DBPASSWORD" ;
	public $common_db = "synath03" ;
	public $common_dbprefix = "PREFIX_" ;
	
	public $remote_host = "localhost" ; 
	public $remote_user = "DBUSER" ; 
	public $remote_password = "DBPASSWORD" ;
	public $remote_db   = "MAINDB" ;
	public $remote_dbprefix = "PREFIX_" ; 
	
	// Absolute Path of site directory in the server. Used for uploading photos from actions/ activities
	public $abs_path = "/media/Data/101www/htdocs/ELLAK/synathina.gr/synathina/" ;  
	
	
	
	public $live_site = 'http://synathina.gr'; // it is also used for sending links by emails to new users
	public $secret = 'qiwhfiUPugPigtiygpiugiugUI';
	public $gzip = '0';
	public $error_reporting = 'maximum';  // for DEBUGing porpuces. Set it to "none" for production enviroment
	public $helpurl = 'https://help.joomla.org/proxy/index.php?option=com_help&amp;keyref=Help{major}{minor}:{keyref}';
	public $ftp_host = '';
	public $ftp_port = '';
	public $ftp_user = '';
	public $ftp_pass = '';
	public $ftp_root = '';
	public $ftp_enable = '0';
	public $offset = 'UTC';
	public $mailonline = '1';
	public $mailer = 'mail';
	public $mailfrom = 'no-reply@synathina.gr'; // used also when sending email to new users
	public $fromname = 'SynAth';
	public $sendmail = '/usr/sbin/sendmail';
	public $smtpauth = '0';
	public $smtpuser = '';
	public $smtppass = '';
	public $smtphost = 'localhost';
	public $smtpsecure = 'none';
	public $smtpport = '25';
	public $caching = '0';
	public $cache_handler = 'file';
	public $cachetime = '15';
	public $cache_platformprefix = '0';
	public $MetaDesc = 'SynAth Description ';
	public $MetaKeys = '';
	public $MetaTitle = '1';
	public $MetaAuthor = '1';
	public $MetaVersion = '0';
	public $robots = '';
	public $sef = '1';
	public $sef_rewrite = '0';
	public $sef_suffix = '0';
	public $unicodeslugs = '0';
	public $feed_limit = '10';
	public $feed_email = 'none';
	public $log_path = '/a_writable_path_of_your_choice';
	public $tmp_path = '/a_writable_path_of_your_choice';
	public $lifetime = '15';
	public $session_handler = 'database';
}