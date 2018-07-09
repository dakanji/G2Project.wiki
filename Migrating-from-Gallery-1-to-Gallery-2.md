== Migrating from Gallery 1 to Gallery 2 ==

===Read First===
For optimum results, please read this entire page before starting, then follow these steps.  Make notes along the way (esp. errors encountered) and make suggestions for the completeness of this document.

The cleanup script ''find_orphans'' and ''validate_albums'' are an important part of the pre-migration preparation.  These scripts were introduced with version 1.5.  If you are running a pre-1.5 version, please consider that upgrade first.  Then come back and upgrade to Gallery 2.

=== Overview ===
Upgrading from Gallery v1 to Gallery 2 is a little different than just upgrading to a newer Gallery v1.x version.  These are the steps that we'll walk you through:
# Prepare the migration (verify the integrity of your Gallery v1 installation and create a backup)
# Install Gallery 2 in another folder on the same server
# Prepare your Gallery 2 installation to handle all your Gallery v1 data
# Import your Gallery v1 data to Gallery 2
# Remove your Gallery v1 installation from the server
# (optional) Ensure your old Gallery v1 URLs still work with Gallery 2

==Pre-Migration Prep==
# Backup your existing Gallery v1 albums.
# Download the backup if you have not downloaded it already.
# Log into the admin account at your gallery website
# Run the ''find_orphans'' script on your Gallery v1 site <tt><nowiki>http://www.example.com/gallery/tools/find_orphans.php</nowiki></tt>. Fix any problems that it finds. (Note: The find_orphans and validate_albums scripts do not exist prior to v1.5.)
# Run the ''validate_albums'' script in your Gallery v1 site (<tt><nowiki>http://www.example.com/gallery/tools/validate_albums.php</nowiki></tt>). Fix any problems that it finds, else the migration won't be successful.
# If these tools fail, either your g1 is broken or you do not have enough memory allocated to your g1. To increase the memory given to these gallery tools: add "php_value memory_limit ''32''M" to the ".htaccess" file in your gallery directory. Fix that first, then fix any problems found by these tools, then try to migrate.
# Rename your Gallery v1 application folder (likely '../gallery') to "g1" (We will use the original gallery folder for the Gallery 2 install).  Modify your web server configuration to reflect the folder change if necessary.  You may also need to modify your "g1" .htaccess file if you were using mod_rewrite for search-engine friendly URLs.
# Backup the 'config.php' in your g1 folder.
# Reconfigure your Gallery v1 install to reflect the folder change by going to <tt><nowiki>http://www.example.com/g1/setup/</nowiki></tt> Alternately, edit your 'config.php' '''and''' '.htaccess' so that your gallery will work in the new location. (see [[#Notes|Notes]] below for lines to change in 'config.php')
# Visit every album in your Gallery v1 site. (optional)

Your Gallery v1 installation should now be bulletproof.  Hooray!  


...Time to move to Gallery 2.

==Install Gallery 2==

# Install Gallery 2 into a new folder called gallery (e.g. extract and rename gallery2 to gallery)
# Run the Gallery 2 installer.  (see:[[ Gallery2:How_do_I_Install_Gallery2|Gallery2 Install Instructions]] ) (<tt><nowiki>http://www.example.com/gallery/install/</nowiki></tt>) For your storage directory choose a new, empty folder. DO NOT choose your Gallery v1 albums directory.  We will import them later.
# Do not put your Gallery v1 albums into your Gallery 2 data directory.  We will import them later.
# Login to Gallery 2 site using the admin user you created during install.
# Go to site admin. 
# In site admin -&gt; Plugins, deactivate GD unless you REALLY need it.  GD uses a lot of memory and may interfere with the import of data from Gallery v1. see: [[Installing_an_Image_Processing_Library]]
# In site admin -&gt; Plugins, [[Gallery2:Installing_Additional_Components#Installing_Plugins|activate the URL rewrite module]]. (Note: during install Gallery 2 directs you to lock down the directory access.  You will have to grant access to .htaccess in order to complete this step)
# If you want to import user comments from Gallery v1, [[Gallery2:Installing_Additional_Components#Installing_Plugins|activate the Gallery 2 comment module]].
# [[Gallery2:Installing_Additional_Components#Installing_Plugins|Install and activate the Gallery 2 ''Custom field'' and ''Hidden Items'' modules]] to ensure that all your Gallery v1 data is imported to Gallery 2.   If it is missing go to --> plugins --> get more plugins to download and install.
# Ensure that the ''Square thumbs'' module in Gallery 2 is not active in case you don't want that all thumbnails are square (instead of having the same aspect ratio as the original photos).
# Ensure that the Plugin Migration is installed. If it is missing go to --> plugins --> get more plugins -> Migration --> and download this plugin.
# Create a test album.
# Upload images to that test album.  Refresh the page to see what you uploaded.
# Verify that the images have uploaded correctly and that thumbnails were created.

If there are problems with your Gallery 2 installation, fix those problems first.  Migration can only occur after Gallery 2 has been installed and is in working order.

==Data Migration==

=== Import Users ===
# Go to site admin -&gt; import Gallery v1 (near the bottom of the Admin Option menu).
# On the Select Gallery page, enter Gallery v1 albums dir path (absolute filesystem path).  (This is in your config.php for gallery1). Click Submit.
# On the Choose Objects page, select the users that you want to import from Gallery v1.  Click Submit.
# On the Confirm Import page, verify that all of your users are listed on this page. (''Note:'' Gallery 2 has a default 'guest' account, which is used for unregistered users. If your Gallery v1 installation also had an account named 'guest', then you should change the name of the Gallery 2 'guest' account to something else, for example 'g2_guest', prior to importing users.) Click Submit.
# On the Importing page there should be an orange progress bar.  In the upper right hand corner there should be a memory display.
## Should the import fail at this point: 
### Take note of the memory display in the upper right hand corner no matter what it says.  Copy and paste this text somewhere.
### Note whether or not it says "Continue" below the orange bar.
### If any errors show up, please take note of those errors now.  Copy and paste the full text somewhere.
### Refer to the troubleshooting part of this page now. [[Gallery2:migration#Troubleshooting|Troubleshooting]]

Your users should be correctly imported now.

=== Import Album Data ===
# If everything went fine, click "import more data"
# You should end up on the Select Gallery page.  Your path from last time should be available for you to click.
##Click it, then submit.
# On the Choose Objects page, select the albums that you want to import.
## If your items (photos) had Descriptions, for the "Set description" choose "Custom field" and enter "Description".
# Select a few albums to import as a test (this step will copy all these albums including all files). Click Submit.
# On the Confirm Import page, verify that all of your selected albums are listed. Click Submit.
# On the Importing page there should be an orange progress bar here.  In the upper right hand corner there should be a memory display.
## Should the import fail at this point: 
## Take note of the memory display in the upper right hand corner no matter what it says.  Copy and paste this text somewhere.
## Note whether or not it says "Continue" below the orange bar.
## If any errors show up, please take note of those errors.  Copy and paste the full text somewhere and refer to the troubleshooting section of this page. [[Gallery2:migration#Troubleshooting|Troubleshooting]]
# If the import of these albums is successful, you can delete these albums from your Gallery v1 albums directory.
# Click "import more data" to continue to import until all your g1 albums have been imported. Import only a few hundred MB worth of photos at a time to prevent reaching the memory usage cap.
# If you plan on keeping your Gallery v1 site on-line, after the import completes, place the new .htaccess file into your old Gallery v1 albums/ directory.
## If there exists already a file with the name ".htaccess" in your Gallery v1 albums/ directory, replace it with the following .htaccess file
## If there's no .htaccess file in this albums/ directory yet, copy the following .htaccess file to this directory
## The new .htaccess file can be downloaded from "site admin" -> "Admin->import->Gallery v1" and it needs to be placed into your old Gallery v1 albums/ directory
## If you disabled gd before starting your import, re-enable it on the Admin->Modules page.

== Preserving Gallery v1 URLs ==
All your Gallery v1 image and photo / album page URLs will still work after the migration to Gallery 2 if you follow these steps:
=== Keep the ''Migration'' Module ===
Never ever uninstall the Gallery 2 ''Migration'' module! This module remembers how to map your Gallery v1 URLs to Gallery 2 items / URLs. If this module has been uninstalled, all its data is lost and your Gallery v1 URLs will no longer work. Keep this module activated. If it's deactivated, URL forwarding won't work until you activate the module again.

We suggest you [[Gallery2:How_do_I_Make_Backups_of_My_Database|create a backup of your Gallery 2 database]] right after you're done with importing all Gallery v1 data.

=== Enable the G1->G2 URL Rewrite Rule ===
* We assume you already installed and activated the ''URL Rewrite'' module.
* Go to ''Site Admin'' -> ''URL Rewrite'' and enable the ''G1->G2 Mapping'' rule.
* Don't forget to click ''Save'' :)

=== Add New .htaccess Files in Your Gallery v1 and Gallery v1 albums Folder ===
Follow the ''URL Redirection'' instructions that are shown on the ''Site Admin'' -> ''Import: Gallery v1'' page once some albums have been imported.

* Basically, you need to add a .htaccess file with the contents as shown on that page in your Gallery v1 albums/ folder such that Gallery v1 image URLs are forwarded to Gallery 2 and still work.
* You can delete the contents of your Gallery v1 albums/ folder, but the folder itself and the new .htaccess must stay in place to keep the old URLs working.
* If your Gallery 2 is installed in a different folder than your Gallery v1 used to be installed, you need to keep the old Gallery v1 folder in place (it can be empty) and you need to put the new .htaccess file in that folder to forward all album / photo page requests to Gallery 2.

== Notes ==

* You will likely need to increase the PHP memory size limit in order for the import to finish successfully.  Setting memory_limit to 32M worked for a gallery with approximately 4000 images.  This is usually the fault of gallery1's poor design.  If you can set the memory limit to a higher value like 64M or 128M for the duration of the migration, please do so.

See: [[Gallery1:FAQ#Why_do_I_get_the_error_Allowed_memory_size_of_Xxx_bytes_exhausted.3F|Gallery v1:FAQ Allowed Memory Size]]

* Gallery v1 and v2 have different album and item metadata fields and field lengths.  If you have relatively long summaries or titles, the default settings will likely truncate those.  The import process allows you to change the mappings.  The following mapping does a better job of preserving data than the defaults:
** Filename -> Title
** Caption -> Summary
** Caption -> Description

* Gallery v1's concept of "hidden" albums is available via the Gallery 2 [[Gallery2:Modules:hidden|hidden module]].  Be sure to install and enable the hidden module, and then verify the hidden attribute in each appropriate album's <b>General</b> tab.

* Verify special permissions after importing.  If there is any disparity from your gallery1 installation, please let us know.

* The following Gallery v1.x config.php lines contain path entries, and will likely need editing in order to migrate
**$gallery->app->albumDir 
**$gallery->app->photoAlbumURL 
**$gallery->app->albumDirURL
**$gallery->app->movieThumbnail 
**$gallery->app->userDir

If you have any problems, please post any error given as text in a forum post in the gallery support forum with a title that includes one of these words: "import," "migrate", or "migration."  Please read the entirety of this page and include all the information that we ask for in your post.

== Troubleshooting ==

'''TAKE NOTES WHEN YOU RUN INTO PROBLEMS!!!'''
Check the [http://galleryproject.org/support Support] page for details on getting help with your Gallery installation.  Reading through this section and providing the information listed below will help others help you faster.

* If the migration stops at any point, please take note of the memory display in the upper right hand corner no matter what it says.  Copy and paste this text somewhere.
* If it stops, please note whether or not it says "Continue" below the orange bar.
* If any errors show up, please take note of those errors.  Copy and paste the full text of the errors somewhere.
* If the migration simply stops at any time, copy the name of the album and/or item that was being processed when it stopped.  Paste it somewhere.
* If the import fails during a particular album, please try importing that album by itself first.
* If the import fails on a particular image or movie, please '''make sure that the original version of the image or movie exists''' in your Gallery v1 site first.
* If the image or movie exists, please download the original image or movie to your computer and upload it to Gallery 2 site outside of the import process.  If it works or does not work, let us know.
* If you do not have ANY memory amount shown there, you must share your browser version.
* If you problem relates to incorrect non-ascii characters, please include the name of the character set from which you were importing.
* Copy the names of all of the modules that you have active.  Paste this somewhere.

Take all of the stuff that you have pasted and put it into your post.

It is very helpful to have a link to your Gallery v1 and Gallery 2 installations.  It is not usually helpful to have a link to a zip file of anything unless we ask for it.

If you do not get an error, but get a blank screen, a timeout, or some other non helpful thing, please check your apache error log if possible and check for a line like 'memory allocation error, tried to allocate x bytes.'  If you get such a line, please let us know.  If you get any other line, please let us know.

* If you use the option to enter Custom G1-fields for G2's "Summary" and "Description" entries, '''EXIF data''' might not appear in your G2, depending on your settings. If you absolutely want to see EXIF info, leave these options at "Blank", instead of "Custom fields" (at the expense of losing fields from your G1 of course).

