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
